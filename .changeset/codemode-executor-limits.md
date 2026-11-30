---
"@cloudflare/codemode": patch
---

`DynamicWorkerExecutor` takes `limits` (`cpuMs`, `subRequests`) and passes them to the Worker Loader, so a CPU limit can stop sandbox code that never yields, which `timeout` cannot (#3494).
