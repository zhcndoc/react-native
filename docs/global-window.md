---
id: global-window
title: window
---

[`window`](https://developer.mozilla.org/en-US/docs/Web/API/Window/window) is an alias for [`globalThis`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis), as defined in Web specifications.

The use of `globalThis` is recommended over `window`.

`globalThis`（因而也包括 `window`）是一个 [`EventTarget`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget)，因此可以在全局使用 [`addEventListener()`](global-addEventListener)、[`removeEventListener()`](global-removeEventListener) 和 [`dispatchEvent()`](global-dispatchEvent)。
