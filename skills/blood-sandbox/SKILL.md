---
name: blood-sandbox
description: "Blood capability-path validation examples — inspect, test and integrate within stated limits."
---

# blood-sandbox

Read the root README and SECURITY before integration.

```sh
blood check && blood test && blood lint
```

Scope: String checks only; no symlink or kernel isolation. Use OS sandboxing for untrusted code.
