---
id: global-TextDecoder
title: TextDecoder
---

Web 规范定义的全局 [`TextDecoder`](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder) 类。它将字节解码为字符串。

```tsx
const decoder = new TextDecoder();
decoder.decode(new Uint8Array([104, 195, 169, 121])); // 'héy'
```

---

# 参考

## 构造函数

```ts
new TextDecoder(label?: string, options?: {fatal?: boolean, ignoreBOM?: boolean});
```

`label` 默认为 `'utf-8'`。标签按照[编码标准](https://encoding.spec.whatwg.org/#names-and-labels)进行匹配，因此可以使用 `'utf8'`、`'latin1'` 或 `'ascii'` 等别名。

与浏览器不同，这里仅支持以下编码：

- `utf-8`
- `utf-16le`, `utf-16be`
- 单字节编码：`ibm866`、`iso-8859-2` 到 `iso-8859-8`、`iso-8859-8-i`、`iso-8859-10`、`iso-8859-13` 到 `iso-8859-16`、`koi8-r`、`koi8-u`、`macintosh`、`windows-874`、`windows-1250` 到 `windows-1258` 和 `x-mac-cyrillic`。标签 `'latin1'`、`'iso-8859-1'` 和 `'ascii'` 都会解析为 `windows-1252`。

不支持 `shift_jis`、`euc-jp`、`euc-kr`、`gbk`、`gb18030` 和 `big5` 等传统多字节编码，也不支持 `x-user-defined`。使用任何不受支持的标签都会抛出 `RangeError`。

## 实例属性

### `encoding`

编码的规范名称，例如标签 `'latin1'` 对应的 `'windows-1252'`。

### `fatal`

如果输入无效时会抛出 `TypeError`，则此值为 `true`。默认情况下（`false`），无效字节会被替换为 U+FFFD。

### `ignoreBOM`

如果输出中保留了开头的字节顺序标记，则此值为 `true`。默认情况下（`false`），会移除该标记。

## 实例方法

### `decode()`

```ts
decode(
  input?: ArrayBuffer | ArrayBufferView,
  options?: {stream?: boolean},
): string;
```

解码 `input`（可以是 `ArrayBuffer`、类型化数组或 `DataView`）。使用 `{stream: true}` 时，会保留末尾不完整的多字节序列，等到下次调用 `decode()` 时再补全。
