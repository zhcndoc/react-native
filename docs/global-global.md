---
id: global-global
title: global
---

[`global`](https://nodejs.org/api/globals.html#global) is a legacy alias for [`globalThis`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis), as defined in Node.js.

The use of `globalThis` is recommended over `global`.

`globalThis`（因而也包括 `global`）是一个 [`EventTarget`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget)，因此可以在全局使用 [`addEventListener()`](global-addEventListener)、[`removeEventListener()`](global-removeEventListener) 和 [`dispatchEvent()`](global-dispatchEvent)。
