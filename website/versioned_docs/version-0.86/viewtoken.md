---
id: viewtoken
title: ViewToken 对象类型
---

`ViewToken` 对象作为 `onViewableItemsChanged` 回调参数的一个属性返回（例如在 [FlatList](flatlist) 组件中）。它定义在 [`ViewabilityHelper.js`](https://github.com/react/react-native/blob/main/packages/virtualized-lists/Lists/ViewabilityHelper.js) 中，由 `react-native` 包以 `ListViewToken` 的名称导出。

## 示例

```js
{
  item: {key: "key-12"},
  key: "key-12",
  index: 11,
  isViewable: true
}
```

## 键和值

### `index`

分配给数据元素的唯一数字标识符。

当可视元素不是数据数组中的数据项时，此属性可能为 `null`，例如 [`SectionList`](sectionlist) 的分区标题或分区页脚进入可视区域时。

| 类型   | 可选 |
| ------ | ---- |
| number | Yes  |

### `isViewable`

指定列表元素是否至少有一部分在视口中可见。

| 类型    | 可选 |
| ------- | ---- |
| boolean | No   |

### `item`

项目数据

| 类型 | 可选 |
| ---- | ---- |
| any  | No   |

### `key`

提取到顶层后分配给数据元素的键标识符。

| 类型   | 可选 |
| ------ | ---- |
| string | No   |

### `section`

与 `SectionList` 一起使用时的项目分区数据。

| 类型 | 可选 |
| ---- | ---- |
| any  | Yes  |

## 由以下组件使用

- [`FlatList`](flatlist)
- [`SectionList`](sectionlist)
- [`VirtualizedList`](virtualizedlist)
