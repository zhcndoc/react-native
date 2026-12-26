---
id: global-structuredClone
title: structuredClone
---

Web 规范定义的全局 [`structuredClone()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone) 函数。它会创建值的深拷贝，包括循环引用。

```ts
structuredClone(value: unknown, options?: {transfer?: Array<unknown>}): unknown;
```

```tsx
const original = {date: new Date(), tags: new Set(['a', 'b'])};
original.self = original;

const copy = structuredClone(original);
copy.date instanceof Date; // true
copy.self === copy; // true
```

---

# 参考

## 支持的值

- 原始值，包括 `bigint`（不包括 `symbol`）。
- `Boolean`、`Number` 和 `String` 包装对象，以及 `Date`。
- 普通对象和数组。只复制对象自身可枚举的字符串键属性，访问器属性会按其 getter 的返回值复制为普通值。Symbol 键、原型和类方法会被丢弃。
- `Map`、`Set` 和 `RegExp`。
- `ArrayBuffer`、类型化数组和 `DataView`。
- `Error` 及其内置子类。

传入函数、`symbol` 或 `Promise`、`WeakMap` 等对象时，会抛出名为 `DataCloneError` 的 [`DOMException`](https://developer.mozilla.org/en-US/docs/Web/API/DOMException)。

## 与 Web 规范的差异

:::note
可以传入 `transfer` 选项，但它会被忽略。`ArrayBuffer` 等可转移对象会被复制，不会被移动，原对象也不会分离。
:::
