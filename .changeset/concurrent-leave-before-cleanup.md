---
'@flyva/shared': patch
'@flyva/next': patch
'@flyva/nuxt': patch
---

Keep concurrent transitions from finishing enter/cleanup while leave is still running, so overlapping leave hooks are not torn down early.
