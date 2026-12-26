---
id: linking
title: 关联
---

import Tabs from '@theme/Tabs'; import TabItem from '@theme/TabItem'; import constants from '@site/core/TabsConstants';

`Linking` 为你提供了一个通用接口，用于与传入和传出的应用链接交互。

每个链接（URL）都有一个 URL Scheme，一些网站会以前缀 `https://` 或 `http://` 开头，其中 `http` 就是 URL Scheme。我们简称它为 scheme。

除了 `https` 之外，你大概也熟悉 `mailto` scheme。当你打开一个使用 mailto scheme 的链接时，操作系统会打开一个已安装的邮件应用。同样，也有用于拨打电话和发送短信的 scheme。下面可以阅读更多关于[内置 URL](#built-in-url-schemes) scheme 的内容。

和使用 mailto scheme 类似，也可以通过自定义 url scheme 链接到其他应用。例如，当你收到来自 Slack 的 **Magic Link** 邮件时，**Launch Slack** 按钮就是一个锚点标签，其 href 类似于：`slack://secret/magic-login/other-secret`。和 Slack 一样，你可以告诉操作系统你想处理某个自定义 scheme。当 Slack 应用打开时，它会接收用于打开它的 URL。这通常被称为深度链接。阅读更多关于如何将[深度链接](#get-the-deep-link)带入你的应用。

自定义 URL scheme 并不是在移动端打开应用的唯一方式。例如，如果你想给别人发一个在手机上打开的链接，使用自定义 URL scheme 并不理想，因为用户可能会在桌面端打开邮件，而这个链接在那里无法工作。相反，你应该使用标准的 `https` 链接，例如 `https://www.myapp.io/records/1234546`。在移动端，这些链接可以配置为打开你的应用。在 Android 上，这个功能叫做 **Deep Links**，而在 iOS 上，则称为 **Universal Links**。

### 内置 URL Schemes

如简介中所述，有一些用于核心功能的 URL scheme，存在于每个平台上。下面是一个不完全列表，但涵盖了最常用的 scheme。

| Scheme           | 描述                                        | iOS | Android |
| ---------------- | ------------------------------------------- | --- | ------- |
| `mailto`         | 打开邮件应用，例如：mailto: hello@world.dev | ✅  | ✅      |
| `tel`            | 打开电话应用，例如：tel:+123456789          | ✅  | ✅      |
| `sms`            | 打开短信应用，例如：sms:+123456789          | ✅  | ✅      |
| `https` / `http` | 打开网页浏览器应用，例如：https://expo.dev  | ✅  | ✅      |

### 启用深度链接

<div className="banner-native-code-required">
  <h3>仅适用于包含原生代码的项目</h3>
  <p>以下部分仅适用于已暴露原生代码的项目。如果你使用的是托管式 Expo 工作流，请参阅 Expo 文档中关于 <a href="https://docs.expo.dev/guides/linking/">Linking</a> 的指南，以获得合适的替代方案。</p>
</div>

如果你想在应用中启用深度链接，请阅读下面的指南：

<Tabs groupId="syntax" queryString defaultValue={constants.defaultPlatform} values={constants.platforms}>
<TabItem value="android">

:::info
有关如何在 Android 上添加深层链接支持的说明，请参阅[创建指向应用内容的深层链接 - 为传入链接添加 intent 过滤器](https://developer.android.com/training/app-links/create-deeplinks#adding-filters)。
:::

如果你希望在现有的 MainActivity 实例中接收 intent，可以在 `AndroidManifest.xml` 中将 MainActivity 的 `launchMode` 设置为 `singleTask`。更多信息请参阅 [`<activity>`](https://developer.android.com/guide/topics/manifest/activity-element.html) 文档。

```xml
<activity
  android:name=".MainActivity"
  android:launchMode="singleTask">
```

</TabItem>
<TabItem value="ios">

在 iOS 上，你需要按照[此处](linking-libraries-ios#step-3)第 3 步的说明，将 `LinkingIOS` 文件夹添加到头文件搜索路径。如果还想在应用运行期间监听传入的应用链接，请从 `SceneDelegate` 转发深层链接。如果应用在 `Info.plist` 中声明了 `UIApplicationSceneManifest`，`RCTLinkingManager` 会忽略下方的 `AppDelegate` 链接方法，因此必须改为从 `SceneDelegate` 转发链接。

<Tabs groupId="ios-language" queryString defaultValue={constants.defaultAppleLanguage} values={constants.appleLanguages}>
<TabItem value="objc">

```objc title="SceneDelegate.m"
#import <React/RCTLinkingManager.h>

- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts
{
  [RCTLinkingManager scene:scene openURLContexts:URLContexts];
}
```

如果应用使用 [Universal Links](https://developer.apple.com/ios/universal-links/)，还需要添加以下代码：

```objc title="SceneDelegate.m"
- (void)scene:(UIScene *)scene continueUserActivity:(NSUserActivity *)userActivity
{
  [RCTLinkingManager scene:scene continueUserActivity:userActivity];
}
```

</TabItem>
<TabItem value="swift">

```swift title="SceneDelegate.swift"
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
  RCTLinkingManager.scene(scene, openURLContexts: URLContexts)
}
```

如果应用使用 [Universal Links](https://developer.apple.com/ios/universal-links/)，还需要添加以下代码：

```swift title="SceneDelegate.swift"
func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
  RCTLinkingManager.scene(scene, continue: userActivity)
}
```

</TabItem>
</Tabs>

这些回调只涵盖 scene 已连接时收到的链接。若要处理冷启动时的链接（应用由自定义 URL scheme 或 Universal Link 启动），还需要在启动 React Native 时将 scene 的 `UIScene.ConnectionOptions` 传递给它，否则 [`getInitialURL()`](#getinitialurl) 会解析为 `null`：

<Tabs groupId="ios-language" queryString defaultValue={constants.defaultAppleLanguage} values={constants.appleLanguages}>
<TabItem value="objc">

```objc title="SceneDelegate.m"
- (void)scene:(UIScene *)scene
    willConnectToSession:(UISceneSession *)session
                 options:(UISceneConnectionOptions *)connectionOptions
{
  // ...
  [self.reactNativeFactory startReactNativeWithModuleName:@"HelloWorld"
                                                 inWindow:self.window
                                        connectionOptions:connectionOptions];
}
```

</TabItem>
<TabItem value="swift">

```swift title="SceneDelegate.swift"
func scene(
  _ scene: UIScene,
  willConnectTo session: UISceneSession,
  options connectionOptions: UIScene.ConnectionOptions
) {
  // ...
  reactNativeFactory?.startReactNative(
    withModuleName: "HelloWorld",
    in: window,
    connectionOptions: connectionOptions
  )
}
```

</TabItem>
</Tabs>

完整的 `SceneDelegate` 设置请参阅[使用 SceneDelegate 启动](integration-with-existing-apps#6-bootstrapping-with-scenedelegate)。

<details>
<summary>未使用 UIScene 生命周期的应用</summary>

如果应用未使用 `SceneDelegate`，请改为将以下代码添加到 `AppDelegate`：

<Tabs groupId="ios-language" queryString defaultValue={constants.defaultAppleLanguage} values={constants.appleLanguages}>
<TabItem value="objc">

```objc title="AppDelegate.mm"
// iOS 9.x 或更高版本
#import <React/RCTLinkingManager.h>

- (BOOL)application:(UIApplication *)application
   openURL:(NSURL *)url
   options:(NSDictionary<UIApplicationOpenURLOptionsKey,id> *)options
{
  return [RCTLinkingManager application:application openURL:url options:options];
}
```

如果你的应用正在使用 [Universal Links](https://developer.apple.com/ios/universal-links/)，你还需要添加以下代码：

```objc title="AppDelegate.mm"
- (BOOL)application:(UIApplication *)application continueUserActivity:(nonnull NSUserActivity *)userActivity
 restorationHandler:(nonnull void (^)(NSArray<id<UIUserActivityRestoring>> * _Nullable))restorationHandler
{
 return [RCTLinkingManager application:application
                  continueUserActivity:userActivity
                    restorationHandler:restorationHandler];
}
```

</TabItem>
<TabItem value="swift">

```swift title="AppDelegate.swift"
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
  return RCTLinkingManager.application(app, open: url, options: options)
}
```

如果你的应用正在使用 [Universal Links](https://developer.apple.com/ios/universal-links/)，你还需要添加以下代码：

```swift title="AppDelegate.swift"
func application(
  _ application: UIApplication,
  continue userActivity: NSUserActivity,
  restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    return RCTLinkingManager.application(
      application,
      continue: userActivity,
      restorationHandler: restorationHandler
    )
  }
```

</TabItem>
</Tabs>

</details>

</TabItem>
</Tabs>

---

### 处理深层链接

处理打开你应用的 URL 有两种方式。

#### 1. 如果应用已经打开，应用会被置于前台，并触发 Linking 的 'url' 事件

你可以使用 `Linking.addEventListener('url', callback)` 来处理这些事件——它会用链接的 URL 调用 `callback({url})`

#### 2. 如果应用尚未打开，它会被启动，且 url 会作为 initialURL 传入

你可以使用 `Linking.getInitialURL()` 来处理这些事件——它会返回一个 Promise，如果存在则解析为该 URL。

---

## 示例

### 打开链接和深度链接（Universal Links）

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=ios,android&ext=js
import {useCallback} from 'react';
import {Alert, Button, Linking, StyleSheet, View} from 'react-native';

const supportedURL = 'https://google.com';

const unsupportedURL = 'slack://open?team=123456';

const OpenURLButton = ({url, children}) => {
  const handlePress = useCallback(async () => {
    // 检查使用自定义 URL scheme 的链接是否受支持。
    const supported = await Linking.canOpenURL(url);

    if (supported) {
      // 使用某个应用打开链接，如果 URL scheme 是 "http"，则应由移动端的某个浏览器打开该网页链接
      await Linking.openURL(url);
    } else {
      Alert.alert(`不知道如何打开这个 URL：${url}`);
    }
  }, [url]);

  return <Button title={children} onPress={handlePress} />;
};

const App = () => {
  return (
    <View style={styles.container}>
      <OpenURLButton url={supportedURL}>打开受支持的 URL</OpenURLButton>
      <OpenURLButton url={unsupportedURL}>打开不受支持的 URL</OpenURLButton>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=ios,android&ext=tsx
import {useCallback} from 'react';
import {Alert, Button, Linking, StyleSheet, View} from 'react-native';

const supportedURL = 'https://google.com';

const unsupportedURL = 'slack://open?team=123456';

type OpenURLButtonProps = {
  url: string;
  children: string;
};

const OpenURLButton = ({url, children}: OpenURLButtonProps) => {
  const handlePress = useCallback(async () => {
    // 检查使用自定义 URL scheme 的链接是否受支持。
    const supported = await Linking.canOpenURL(url);

    if (supported) {
      // 使用某个应用打开链接，如果 URL scheme 是 "http"，则应由移动端的某个浏览器打开该网页链接
      await Linking.openURL(url);
    } else {
      Alert.alert(`不知道如何打开这个 URL：${url}`);
    }
  }, [url]);

  return <Button title={children} onPress={handlePress} />;
};

const App = () => {
  return (
    <View style={styles.container}>
      <OpenURLButton url={supportedURL}>打开受支持的 URL</OpenURLButton>
      <OpenURLButton url={unsupportedURL}>打开不受支持的 URL</OpenURLButton>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
</Tabs>

### 打开自定义设置

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=ios,android&ext=js
import {useCallback} from 'react';
import {Button, Linking, StyleSheet, View} from 'react-native';

const OpenSettingsButton = ({children}) => {
  const handlePress = useCallback(async () => {
    // 如果应用有自定义设置，则打开它
    await Linking.openSettings();
  }, []);

  return <Button title={children} onPress={handlePress} />;
};

const App = () => {
  return (
    <View style={styles.container}>
      <OpenSettingsButton>打开设置</OpenSettingsButton>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=ios,android&ext=tsx
import {useCallback} from 'react';
import {Button, Linking, StyleSheet, View} from 'react-native';

type OpenSettingsButtonProps = {
  children: string;
};

const OpenSettingsButton = ({children}: OpenSettingsButtonProps) => {
  const handlePress = useCallback(async () => {
    // 如果应用有自定义设置，则打开它
    await Linking.openSettings();
  }, []);

  return <Button title={children} onPress={handlePress} />;
};

const App = () => {
  return (
    <View style={styles.container}>
      <OpenSettingsButton>打开设置</OpenSettingsButton>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
</Tabs>

### 获取深度链接

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=ios,android&ext=js
import {useState, useEffect} from 'react';
import {Linking, StyleSheet, Text, View} from 'react-native';

const useInitialURL = () => {
  const [url, setUrl] = useState(null);
  const [processing, setProcessing] = useState(true);

  useEffect(() => {
    const getUrlAsync = async () => {
      // 获取用于打开应用的深度链接
      const initialUrl = await Linking.getInitialURL();

      // setTimeout 仅用于测试目的
      setTimeout(() => {
        setUrl(initialUrl ?? null);
        setProcessing(false);
      }, 1000);
    };

    getUrlAsync();
  }, []);

  return {url, processing};
};

const App = () => {
  const {url: initialUrl, processing} = useInitialURL();

  return (
    <View style={styles.container}>
      <Text>
        {processing
          ? '正在处理来自深度链接的初始 url'
          : `深度链接是：${initialUrl || '无'}`}
      </Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=ios,android&ext=tsx
import {useState, useEffect} from 'react';
import {Linking, StyleSheet, Text, View} from 'react-native';

const useInitialURL = () => {
  const [url, setUrl] = useState<string | null>(null);
  const [processing, setProcessing] = useState(true);

  useEffect(() => {
    const getUrlAsync = async () => {
      // 获取用于打开应用的深度链接
      const initialUrl = await Linking.getInitialURL();

      // setTimeout 仅用于测试目的
      setTimeout(() => {
        setUrl(initialUrl ?? null);
        setProcessing(false);
      }, 1000);
    };

    getUrlAsync();
  }, []);

  return {url, processing};
};

const App = () => {
  const {url: initialUrl, processing} = useInitialURL();

  return (
    <View style={styles.container}>
      <Text>
        {processing
          ? '正在处理来自深度链接的初始 url'
          : `深度链接是：${initialUrl || '无'}`}
      </Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
</Tabs>

### 发送 Intent（Android）

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Linking%20Example&supportedPlatforms=android&ext=js
import {useCallback} from 'react';
import {Alert, Button, Linking, StyleSheet, View} from 'react-native';

const SendIntentButton = ({action, extras, children}) => {
  const handlePress = useCallback(async () => {
    try {
      await Linking.sendIntent(action, extras);
    } catch (e) {
      Alert.alert(e.message);
    }
  }, [action, extras]);

    return <Button title={children} onPress={handlePress} />;
};

const App = () => {
  return (
    <View style={styles.container}>
      <SendIntentButton action="android.intent.action.POWER_USAGE_SUMMARY">
        电量使用摘要
      </SendIntentButton>
      <SendIntentButton
        action="android.settings.APP_NOTIFICATION_SETTINGS"
        extras={[
          {
            key: 'android.provider.extra.APP_PACKAGE',
            value: 'com.facebook.katana',
          },
        ]}>
        应用通知设置
      </SendIntentButton>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Linking%20Example&ext=tsx
import {useCallback} from 'react';
import {Alert, Button, Linking, StyleSheet, View} from 'react-native';

type SendIntentButtonProps = {
  action: string;
  children: string;
  extras?: Array<{
    key: string;
    value: string | number | boolean;
  }>;
};

const SendIntentButton = ({
  action,
  extras,
  children,
}: SendIntentButtonProps) => {
  const handlePress = useCallback(async () => {
    try {
      await Linking.sendIntent(action, extras);
    } catch (e: any) {
      Alert.alert(e.message);
    }
  }, [action, extras]);

  return <Button title={children} onPress={handlePress} />;
};

const App = () => {
  return (
    <View style={styles.container}>
      <SendIntentButton action="android.intent.action.POWER_USAGE_SUMMARY">
        电量使用摘要
      </SendIntentButton>
      <SendIntentButton
        action="android.settings.APP_NOTIFICATION_SETTINGS"
        extras={[
          {
            key: 'android.provider.extra.APP_PACKAGE',
            value: 'com.facebook.katana',
          },
        ]}>
        应用通知设置
      </SendIntentButton>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

</TabItem>
</Tabs>

# Reference

## Methods

### `addEventListener()`

```tsx
static addEventListener(
  type: 'url',
  handler: (event: {url: string}) => void,
): EventSubscription;
```

监听 `url` 类型的事件并提供处理函数，即可处理 Linking 的变化。返回一个 [`EventSubscription`](eventsubscription)。

---

### `canOpenURL()`

```tsx
static canOpenURL(url: string): Promise<boolean>;
```

确定已安装的应用是否可以处理给定的 URL。

该方法返回一个 `Promise` 对象。当系统确定给定的 URL 是否可以被处理后，promise 将被 resolve，且第一个参数表示它是否可以被打开。

在 Android 上，如果无法检查某个 URL 能否打开，或者应用以 Android 11（SDK 30）为目标却没有在 `AndroidManifest.xml` 中指定相关的 intent 查询，`Promise` 就会被拒绝。同样，在 iOS 上，如果没有在 `Info.plist` 的 `LSApplicationQueriesSchemes` 键中添加相应的 URL 方案，Promise 也会被拒绝（见下文）。

**Parameters:**

| Name                                                     | Type   | Description    |
| -------------------------------------------------------- | ------ | -------------- |
| url <div className="label basic required">Required</div> | string | 要打开的 URL。 |

:::note
对于网页 URL，必须相应设置协议（`"http://"`, `"https://"`）！
:::

:::warning
此方法在 iOS 9+ 上有一些限制。根据 [Apple 官方文档](https://developer.apple.com/documentation/uikit/uiapplication/1622952-canopenurl)：

- 如果你的应用链接的是更早版本的 iOS，但运行在 iOS 9.0 或更高版本上，你最多可以调用此方法 50 次。达到该限制后，后续调用将始终解析为 `false`。如果用户重新安装或升级应用，iOS 会重置该限制。
- 从 iOS 9 开始，你的应用还需要在 `Info.plist` 中提供 `LSApplicationQueriesSchemes` 键，否则 `canOpenURL()` 将始终解析为 `false`。
  :::

:::info
当面向 Android 11（SDK 30）时，你必须在 `AndroidManifest.xml` 中为要处理的 scheme 指定 intents。常见 intents 列表可在[这里](https://developer.android.com/guide/components/intents-common)找到。

例如，要处理 `https` scheme，需要将以下内容添加到你的 manifest 中：

```
<manifest ...>
  <queries>
    <intent>
      <action android:name="android.intent.action.VIEW" />
      <data android:scheme="https"/>
    </intent>
  </queries>
</manifest>
```

:::

---

### `getInitialURL()`

```tsx
static getInitialURL(): Promise<string | null>;
```

如果应用启动是由某个 app link 触发的，它将返回该链接的 URL，否则返回 `null`。

:::info
要在 Android 上支持深层链接，请参阅[创建指向应用内容的深层链接 - 从传入的 intent 中读取数据](https://developer.android.com/training/app-links/create-deeplinks#handling-intents)。
:::

:::tip
当 Remote JS Debugging 处于活动状态时，`getInitialURL` 可能会返回 `null`。请关闭调试器以确保它能够被传递。
:::

---

### `openSettings()`

```tsx
static openSettings(): Promise<void>;
```

打开设置应用，并显示应用自定义的设置（如果有）。

---

### `openURL()`

```tsx
static openURL(url: string): Promise<any>;
```

尝试使用已安装应用中的任意一个打开给定的 `url`。

你可以使用其他 URL，例如位置（如 Android 上的 `"geo:37.484847,-122.148386"` 或 iOS 上的 `"https://maps.apple.com/?ll=37.484847,-122.148386"`）、联系人或任何其他可由已安装应用打开的 URL。

该方法返回一个 `Promise` 对象。如果用户确认打开对话框或 URL 自动打开，promise 将被 resolve。如果用户取消打开对话框，或者没有为该 URL 注册的应用，promise 将被 reject。

**Parameters:**

| Name                                                     | Type   | Description    |
| -------------------------------------------------------- | ------ | -------------- |
| url <div className="label basic required">Required</div> | string | 要打开的 URL。 |

:::note
如果系统不知道如何打开指定的 URL，此方法将失败。如果你传入的是非 http(s) URL，最好先检查 `canOpenURL()`。对于网页 URL，必须相应设置协议（`"http://"`, `"https://"`）！
:::

:::warning
此方法在模拟器中的行为可能不同，例如在 iOS 模拟器中无法处理 `"tel:"` 链接，因为无法访问拨号器应用。
:::

---

### `sendIntent()` <div className="label android">Android</div>

```tsx
static sendIntent(
  action: string,
  extras?: Array<{key: string; value: string | number | boolean}>,
): Promise<void>;
```

使用 extras 启动一个 Android intent。

**Parameters:**

| Name                                                        | Type                                                       |
| ----------------------------------------------------------- | ---------------------------------------------------------- |
| action <div className="label basic required">Required</div> | string                                                     |
| extras                                                      | `Array<{key: string, value: string ｜ number ｜ boolean}>` |
