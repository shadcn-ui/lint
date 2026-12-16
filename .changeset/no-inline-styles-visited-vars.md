---
"@shadcn/lint": patch
---

Track visited variables in `no-inline-styles` when resolving custom property color values, preventing stack overflows on cyclic references and exponential traversal on shared branches.
