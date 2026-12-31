# blood-sandbox — lexical path validation for Blood

Unofficial, experimental library with one pure function: `blood_sandbox.is_safe_relative(path: str) -> bool`.

It rejects empty or absolute-looking paths, backslashes, colons, empty path segments, `.`, and `..` segments. For example, it accepts `data/config.json` and rejects `../secret`. It does **not** inspect or resolve filesystem objects, symlinks, mount points, hard links or races; it is not an OS sandbox or a complete path security policy.

## Quick start

```sh
blood check --frozen
blood test --frozen
blood lint --frozen
```

The two tests cover accepted examples and rejected traversal/ambiguous paths.

| Question | Answer |
| --- | --- |
| Can I use this to run hostile native code? | No. Use OS isolation and independently reviewed capability enforcement. |
| Does it access the filesystem? | No; the function examines only the supplied string. |
| What compiler is targeted? | Blood 0.0.28. |

[Source](lib.blood) · [Manifest](package.blood) · [LLM index](llms.txt) · [Security](SECURITY.md)

Independent [Blood Programming Language community](https://github.com/blood-programming-language) project maintained by [@CodesbyFebin](https://github.com/CodesbyFebin). Upstream: [anomalyco/blood](https://github.com/anomalyco/blood).
