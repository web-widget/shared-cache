---
"@web-widget/shared-cache": patch
---

Keep `options.signal` off `request.sharedCache` in `resolveWithCache` and prefer `outerSignal` over `revalidationRequest.signal` during revalidation.
