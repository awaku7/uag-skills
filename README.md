# uag-skills

A collection of skills for [UAG (agentcli)](https://github.com/awaku7/agentcli)
and other APM-compatible agents, distributed as an
[APM](https://github.com/microsoft/apm) package.

## Skills

| Skill | Description |
|-------|-------------|
| [apk-analysis](.apm/skills/apk-analysis/SKILL.md) | Analyze an Android APK: jadx for the Java/Kotlin layer, nm/readelf triage of native `.so` libraries, Kuna decompilation, and Unicorn single-function execution when static reading is not enough. |

## Install

With APM:

```bash
apm install awaku7/uag-skills
# or just one skill:
apm install awaku7/uag-skills --skill apk-analysis
```

In UAG, installed APM skills are picked up through the `skills_apm` tool
(`:skills apm use`).

You can also copy a skill folder by hand into any skill root UAG searches,
for example `~/.uag/skills/<skill-name>/`.

## License

Apache-2.0
