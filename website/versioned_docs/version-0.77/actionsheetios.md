---
id: actionsheetios
title: ActionSheetIOS
---

显示 iOS 原生的 [Action Sheet](https://developer.apple.com/design/human-interface-guidelines/action-sheets) 组件。

## 示例

```SnackPlayer name=ActionSheetIOS%20Example&supportedPlatforms=ios
import React, {useState} from 'react';
import {ActionSheetIOS, Button, StyleSheet, Text} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const [result, setResult] = useState('🔮');

  const onPress = () =>
    ActionSheetIOS.showActionSheetWithOptions(
      {
        options: ['Cancel', 'Generate number', 'Reset'],
        destructiveButtonIndex: 2,
        cancelButtonIndex: 0,
        userInterfaceStyle: 'dark',
      },
      buttonIndex => {
        if (buttonIndex === 0) {
          // 取消操作
        } else if (buttonIndex === 1) {
          setResult(String(Math.floor(Math.random() * 100) + 1));
        } else if (buttonIndex === 2) {
          setResult('🔮');
        }
      },
    );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text style={styles.result}>{result}</Text>
        <Button onPress={onPress} title="Show Action Sheet" />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
  },
  result: {
    fontSize: 64,
    textAlign: 'center',
  },
});

export default App;
```

# 参考

## 方法

### `showActionSheetWithOptions()`

```tsx
static showActionSheetWithOptions: (
  options: ActionSheetIOSOptions,
  callback: (buttonIndex: number) => void,
);
```

显示 iOS 操作表。`options` 对象的类型为 [`ActionSheetIOSOptions`](actionsheetios#actionsheetiosoptions)。

'callback' 函数接受一个参数，即所选项目的从零开始的索引。

最小示例：

```tsx
ActionSheetIOS.showActionSheetWithOptions(
  {
    options: ['Cancel', 'Remove'],
    destructiveButtonIndex: 1,
    cancelButtonIndex: 0,
  },
  buttonIndex => {
    if (buttonIndex === 1) {
      /* 破坏性操作 */
    }
  },
);
```

---

### `dismissActionSheet()`

```tsx
static dismissActionSheet();
```

dismiss 最上层的 iOS action sheet，如果没有呈现 action sheet，则会显示警告。

---

### `showShareActionSheetWithOptions()`

```tsx
static showShareActionSheetWithOptions: (
  options: ShareActionSheetIOSOptions,
  failureCallback: (error: Error) => void,
  successCallback: (success: boolean, method: string) => void,
);
```

显示 iOS 分享 sheet。`options` 对象应包含 `message` 和 `url` 中的一个或两个，并且还可以具有 `subject` 或 `excludedActivityTypes`：

- `url`（string）- 要分享的 URL
- `message`（string）- 要分享的消息
- `subject`（string）- 消息的主题
- `excludedActivityTypes`（数组）- 要从 ActionSheet 中排除的活动

> **注意：** 如果 `url` 指向本地文件，或者是 base64 编码的 uri，则它将指向的文件会被加载并直接分享。通过这种方式，你可以分享图片、视频、PDF 文件等。如果 `url` 指向远程文件或地址，它必须符合 [RFC 2396](https://www.ietf.org/rfc/rfc2396.txt) 中描述的 URL 格式。例如，没有适当协议（HTTP/HTTPS）的 web URL 将不会被分享。

'failureCallback' 函数接受一个参数，一个 error 对象。此对象上定义的唯一属性是一个可选的 `string` 类型的 `stack` 属性。

'successCallback' 函数接受两个参数：

- 一个表示成功或失败的布尔值
- 一个字符串，在成功的情况下，表示分享的方法

## 类型定义

### ActionSheetIOSOptions

| 类型 |
| ------ |
| object |

**属性：**

| 名称 | 类型 | 描述 |
| ------------------------------------------------------------ | -------------------------- | ------------------------------------------------------------------------------- |
| options <div className="label basic required">必填</div> | 字符串数组 | 按钮标题列表。 |
| title | string | 显示在操作表上方的标题。 |
| message | string | 显示在标题下方的消息。 |
| destructiveButtonIndex | 数字或数字数组 | `options` 中具有破坏性操作的按钮索引。 |
| cancelButtonIndex | number | `options` 中取消按钮的索引。 |
| anchor | number | 操作表要锚定到的节点（用于 iPad）。 |
| tintColor | [颜色](colors) | 非破坏性操作按钮的标题颜色。 |
| cancelButtonTintColor | [颜色](colors) | 取消按钮的文本颜色。 |
| disabledButtonTintColor | [颜色](colors) | 已禁用按钮的文本颜色。 |
| userInterfaceStyle | string | 操作表使用的界面样式，可设为 `light` 或 `dark`。 |
| disabledButtonIndices | 数字数组 | 要禁用的按钮索引列表。 |
