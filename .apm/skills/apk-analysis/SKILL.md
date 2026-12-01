---
name: apk-analysis
title: "APK Analysis — jadx, Kuna, and Unicorn"
description: "Use when analyzing an Android APK: unpack it, decompile the Java/Kotlin layer with jadx, triage the native .so libraries (exported symbols, JNI entry points), decompile native code with Kuna, and execute individual native functions with Unicorn when static reading is not enough."
license: Apache-2.0
metadata:
  author: uagent
  version: '0.1'
---

# APK Analysis

Work through an APK in layers: package contents, Java/Kotlin code, then the
native libraries. Read statically first; execute native code only when reading
is not enough.

Only analyze APKs the user owns or is authorized to inspect. Work on a copy in
a scratch directory, never on the original file.

## Tools

Check what is present before starting; install only what the task needs.

| Tool | Purpose | Notes |
|------|---------|-------|
| `unzip` | Unpack the APK (it is a zip) | `apktool` also works and decodes resources |
| `jadx` | Decompile DEX to Java-like source | GitHub release; needs a JRE. GUI and CLI (`jadx`) |
| `nm`, `readelf` | Inspect `.so` symbols and headers | binutils or LLVM tools; use the `-D` / `--dyn-syms` forms for shared libraries |
| `strings` | Quick hints (URLs, file names, messages) | First-pass triage only; not evidence by itself |
| `kuna` | Decompile native code to C pseudocode | Single binary from GitHub releases (Windows/Linux/macOS). Ships its own agent skill: `kuna install-skill` |
| Python + `unicorn` | Execute one native function in isolation | `pip install unicorn`. Used in step 5 only |

## Workflow

### 1. Unpack and take inventory

```bash
mkdir work && cd work
unzip ../app.apk
find . -name '*.so' | sort        # native libraries, per ABI under lib/<abi>/
ls classes*.dex AndroidManifest.xml assets/ res/ 2>/dev/null
```

Note which ABIs are present. Analyze `arm64-v8a` first; it is what current
devices run.

### 2. Read the Java/Kotlin layer with jadx

```bash
jadx -d jadx-out app.apk          # or open the APK in the jadx GUI
```

- Read the decoded `AndroidManifest.xml`: permissions, activities, services,
  receivers, and any `android:extractNativeLibs` / metadata hints.
- Find the native boundary: search for `System.loadLibrary`, `native `
  method declarations, and the classes that call them. These call sites are
  the map to the `.so` work below.
- Follow the logic around each native call: what data goes in (requests,
  device identifiers, file contents) and what is done with the result.

### 3. Triage each `.so`

```bash
nm -D lib/arm64-v8a/libtarget.so | head -50
readelf -d lib/arm64-v8a/libtarget.so | head -20     # NEEDED libraries
strings lib/arm64-v8a/libtarget.so | grep -iE 'https?://|\.json|error' | head
```

What to look for:

- **Entry points always exist.** A shared library cannot hide its dynamic
  symbols. A JNI library exports at least `JNI_OnLoad`. If static JNI naming
  is used, `Java_<package>_<class>_<method>` exports name the entry points
  directly — cross-check them against the `native` declarations from step 2.
- **RegisterNatives**: if there are no `Java_...` exports, the library
  registers its functions at runtime. In `JNI_OnLoad`, find the
  `RegisterNatives` call and its table of `{name, signature, function
  pointer}` entries — the pointers are the entry addresses.
- **Imports** (`nm -D` undefined symbols) show what the library borrows from
  libc and other libraries — a useful fingerprint of what it does
  (file I/O, sockets, crypto, time).

### 4. Decompile the native code with Kuna

Export once to disk and search the output, instead of decompiling the same
function repeatedly:

```bash
kuna decompile-project ./libtarget.so --stream --jobs auto -o ./target.kuna
rg -n 'RegisterNatives|JNI_OnLoad' target.kuna
kuna decompile ./libtarget.so 0x<address> --addr     # one function by address
```

- Start from the JNI entry points found in step 3 and follow the calls
  inward to the function that does the real work (parsing, decryption,
  request building).
- Record for each target function: its address, argument registers
  (what is passed in: buffers, lengths, JNIEnv), and where results land.
  Step 5 needs exactly this.
- Expect stripped binaries: local function names are gone, but the dynamic
  symbols from step 3 and string cross-references still anchor the analysis.

### 5. Execute a single function with Unicorn (only when needed)

When a function is obfuscated or its transform is impractical to
reimplement, run the library's own code instead of rewriting it:

1. Load the `.so` segments into a Unicorn ARM64 context at a chosen base
   address; apply relocations for the symbols you hook.
2. Map a stack, set up the argument registers per the calling convention
   found in step 4, and place input data in mapped memory.
3. Hook the libc calls the function makes (`malloc`, `memcpy`, `strlen`,
   `time`, ...) with minimal implementations; stop execution at the
   function's return address.
4. Read the output buffers / return value from memory.

Validate whatever comes out independently whenever a check exists — for
example a signature that must verify, or a public value that must match a
private one. A result that validates is evidence; a result that does not is
a wrong harness, not a wrong target.

## Decision notes

- **Stripped `.so`**: normal for release builds. Dynamic symbols remain;
  start from `JNI_OnLoad` and the RegisterNatives table.
- **Obfuscation**: do not sink hours into reading flattened control flow by
  hand. Switch to step 5 and let the code run.
- **Packed or self-decrypting code**: static output will look wrong. Note
  it, and prefer execution-based analysis or say it is blocked.
- **No native libraries**: the APK is Java/Kotlin only; steps 3–5 do not
  apply. jadx output plus manifest analysis is the whole job.

## Reporting

Report: the APK's structure (layers, ABIs, libraries), the entry points
found, what each layer does with file paths and addresses as evidence, what
was verified by execution, and what remains unverified. Separate what the
code proves from what strings merely suggest.
