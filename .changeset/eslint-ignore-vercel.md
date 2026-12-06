---
"@dossierhq/eslint-config": patch
---

Ignore the `.vercel/` output directory in the Next.js config, so files Vercel generates during a build (such as `.vercel/adapter-toolbar-script.js`) aren't linted.
