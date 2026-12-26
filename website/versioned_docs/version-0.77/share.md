---
id: share
title: 分享
---

import Tabs from '@theme/Tabs'; import TabItem from '@theme/TabItem'; import constants from '@site/core/TabsConstants';

## 示例

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Example&supportedPlatforms=ios,android&ext=js
import React from 'react';
import {Alert, Share, Button} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const ShareExample = () => {
  const onShare = async () => {
    try {
      const result = await Share.share({
        message:
          'React Native | A framework for building native apps using React',
      });
      if (result.action === Share.sharedAction) {
        if (result.activityType) {
          // 已分享，活动类型为 result.activityType
        } else {
          // 已分享
        }
      } else if (result.action === Share.dismissedAction) {
        // 已取消
      }
    } catch (error) {
      Alert.alert(error.message);
    }
  };
  return (
    <SafeAreaProvider>
      <SafeAreaView>
        <Button onPress={onShare} title="Share" />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default ShareExample;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Example&supportedPlatforms=ios,android&ext=tsx
import React from 'react';
import {Alert, Share, Button} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const ShareExample = () => {
  const onShare = async () => {
    try {
      const result = await Share.share({
        message:
          'React Native | A framework for building native apps using React',
      });
      if (result.action === Share.sharedAction) {
        if (result.activityType) {
          // 已分享，活动类型为 result.activityType
        } else {
          // 已分享
        }
      } else if (result.action === Share.dismissedAction) {
        // 已取消
      }
    } catch (error: any) {
      Alert.alert(error.message);
    }
  };
  return (
    <SafeAreaProvider>
      <SafeAreaView>
        <Button onPress={onShare} title="Share" />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default ShareExample;
```

</TabItem>
</Tabs>

# 参考

## 方法

### `share()`

```tsx
static share(content: ShareContent, options?: ShareOptions);
```

打开一个对话框以分享文本内容。

在 iOS 上，返回一个 Promise，该 Promise 将以一个包含 `action` 和 `activityType` 的对象进行调用。如果用户取消了对话框，Promise 仍会被解决，action 为 `Share.dismissedAction`，所有其他键为 undefined。请注意，某些分享选项可能不会出现在 iOS 模拟器上或无法正常工作。

在 Android 上，返回一个 Promise，该 Promise 将始终被解决，action 为 `Share.sharedAction`。

**属性：**

| 名称                                                         | 类型   | 描述                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------ | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| content <div className="label basic required">必填</div> | [ShareContent](share#sharecontent) | `message` - 要分享的消息<br/>`url` - 要分享的 URL <div className="label ios">iOS</div><br/>`title` - 消息标题 <div className="label android">Android</div><hr/>`url` 和 `message` 至少需要提供一项。 |
| options | [ShareOptions](share#shareoptions) | `dialogTitle` <div className="label android">Android</div><br/>`excludedActivityTypes` <div className="label ios">iOS</div><br/>`subject` - 通过电子邮件分享时的主题 <div className="label ios">iOS</div><br/>`tintColor` <div className="label ios">iOS</div><br/>`anchor` - 操作表应锚定到的节点（用于 iPad） <div className="label ios">iOS</div> |

---

## 属性

### `sharedAction`

```tsx
static sharedAction: 'sharedAction';
```

内容已成功分享。

---

### `dismissedAction` <div className="label ios">iOS</div>

```tsx
static dismissedAction: 'dismissedAction';
```

对话框已取消。

## 类型定义

### ShareContent

此对象有两种形式，一种是 `message` 必填、`url` 可选，另一种是 `url` 必填、`message` 可选。

| 类型 |
| ------ |
| object |

**`message` 必填时的属性：**

| 名称 | 类型 |
| ------------------------------------------------------------ | ------ |
| message <div className="label basic required">必填</div> | string |
| title                                                        | string |
| url                                                          | string |

**`url` 必填时的属性：**

| 名称 | 类型 |
| -------------------------------------------------------- | ------ |
| message                                                  | string |
| title                                                    | string |
| url <div className="label basic required">必填</div> | string |

---

### ShareOptions

| 类型 |
| ------ |
| object |

**属性：**

| 名称 | 类型 |
| --------------------- | ---------------- |
| dialogTitle           | string           |
| excludedActivityTypes | 字符串数组 |
| tintColor | [颜色](colors) |
| subject               | string           |
| anchor                | number           |
