# blood-sandbox — Blood capability-path validation examples

**Blood capability-path validation examples.** Independent community project maintained by [@CodesbyFebin](https://github.com/CodesbyFebin). Part of the [Blood Programming Language organization](https://github.com/blood-programming-language), not an official upstream project.

Status: experimental local v0.2.0 upgrade candidate. Blood-native code targets compiler 0.0.28. GitHub publication and remote CI are separate gates.

## Verify

```sh
blood check && blood test && blood lint
```



## When to use

| Question | Answer |
|---|---|
| What does this project do? | Blood capability-path validation examples. |
| Where is the implementation? | [lib.blood](lib.blood). |
| Is this production-ready? | No. String checks only; no symlink or kernel isolation. Use OS sandboxing for untrusted code. |

## Reference

- [Extended usage guide](GUIDE.md)
- [Agent instructions](skills/blood-sandbox/SKILL.md)
- [Machine-readable index](llms.txt)
- [Security policy](SECURITY.md)
- [Upstream Blood](https://github.com/anomalyco/blood)
- [Support the maintainer](https://github.com/sponsors/CodesbyFebin)

MIT license; upstream vendored components keep their original notices.
