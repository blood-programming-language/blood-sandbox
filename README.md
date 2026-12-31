# blood-sandbox — Blood lexical filesystem and DNS endpoint capability policy helpers

**Blood lexical filesystem and DNS endpoint capability policy helpers.** Independent community project maintained by [@CodesbyFebin](https://github.com/CodesbyFebin). Part of the [Blood Programming Language organization](https://github.com/blood-programming-language), not an official upstream project.

Status: experimental community project; Blood compiler 0.0.28. This v0.2.1 change is a review candidate until merged and CI passes.

## Verify

```sh
blood check && blood test && blood lint && blood build
```



## When to use

| Question | Answer |
|---|---|
| What does this project do? | Blood lexical filesystem and DNS endpoint capability policy helpers. |
| Where is the implementation? | [lib.blood](lib.blood). |
| Is this production-ready? | No. Application-level string checks only; not confinement, symlink resolution, DNS resolution or network enforcement. Use OS isolation and separately verify resolved IP addresses. |

## Reference

- [Extended usage guide](GUIDE.md)
- [Agent instructions](skills/blood-sandbox/SKILL.md)
- [Machine-readable index](llms.txt)
- [Security policy](SECURITY.md)
- [Upstream Blood](https://github.com/anomalyco/blood)
- [Support the maintainer](https://github.com/sponsors/CodesbyFebin)

MIT license; upstream vendored components keep their original notices.

## Related projects

- [Blood Programming Language community](https://github.com/blood-programming-language)
- [Documentation](https://blood-programming-language.github.io/libraries-blood-sandbox.html)
- [blood-mcp](https://github.com/blood-programming-language/blood-mcp)
- [blood-python](https://github.com/blood-programming-language/blood-python)

## Blood toolchain

Manifest: [package.blood](package.blood). Check with Blood 0.0.28: `blood check && blood test && blood lint`. The pinned shared CI also checks the build.
[example.blood](example.blood) is a small Blood-domain example, not a native rewrite of the host-language tool.
