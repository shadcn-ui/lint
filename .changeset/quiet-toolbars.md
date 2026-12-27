---
"@shadcn/lint": patch
---

Skip static JSX string values in `no-inline-styles` so a component's `style={"light"}` prop passes like `style="light"`.
