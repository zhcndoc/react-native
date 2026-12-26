---
id: network
title: 网络
---

import Tabs from '@theme/Tabs'; import TabItem from '@theme/TabItem'; import constants from '@site/core/TabsConstants';

许多移动应用需要从远程 URL 加载资源。你可能希望向 REST API 发起 POST 请求，或者需要从另一台服务器获取一段静态内容。

## 使用 Fetch

React Native 为你的网络需求提供了 [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)。如果你之前使用过 `XMLHttpRequest` 或其他网络 API，Fetch 会让你感到很熟悉。你可以参考 MDN 的 [Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) 指南以获取更多信息。

### 发起请求

要从任意 URL 获取内容，你可以将 URL 传递给 fetch：

```ts
fetch('https://mywebsite.com/mydata.json');
```

Fetch 还接受一个可选的第二个参数，用于自定义 HTTP 请求。你可以指定额外的请求头，或者发起一个 POST 请求：

```ts
fetch('https://mywebsite.com/endpoint/', {
  method: 'POST',
  headers: {
    Accept: 'application/json',
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    firstParam: 'yourValue',
    secondParam: 'yourOtherValue',
  }),
});
```

完整的属性列表请查看 [Fetch Request docs](https://developer.mozilla.org/en-US/docs/Web/API/Request)。

### 处理响应

上面的示例展示了如何发起请求。在许多情况下，你还会希望对响应做一些处理。

网络本质上是一个异步操作。Fetch 方法会返回一个 [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)，这使得编写异步代码变得很直接：

```ts
const getMoviesFromApi = () => {
  return fetch('https://reactnative.dev/movies.json')
    .then(response => response.json())
    .then(json => {
      return json.movies;
    })
    .catch(error => {
      console.error(error);
    });
};
```

你也可以在 React Native 应用中使用 `async` / `await` 语法：

```ts
const getMoviesFromApiAsync = async () => {
  try {
    const response = await fetch(
      'https://reactnative.dev/movies.json',
    );
    const json = await response.json();
    return json.movies;
  } catch (error) {
    console.error(error);
  }
};
```

不要忘记捕获 `fetch` 可能抛出的任何错误，否则它们会被静默丢弃。

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Fetch%20Example&ext=js
import {useEffect, useState} from 'react';
import {ActivityIndicator, FlatList, Text, View} from 'react-native';

const App = () => {
  const [isLoading, setLoading] = useState(true);
  const [data, setData] = useState([]);

  const getMovies = async () => {
    try {
      const response = await fetch('https://reactnative.dev/movies.json');
      const json = await response.json();
      setData(json.movies);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    getMovies();
  }, []);

  return (
    <View style={{flex: 1, padding: 24}}>
      {isLoading ? (
        <ActivityIndicator />
      ) : (
        <FlatList
          data={data}
          keyExtractor={({id}) => id}
          renderItem={({item}) => (
            <Text>
              {item.title}, {item.releaseYear}
            </Text>
          )}
        />
      )}
    </View>
  );
};

export default App;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Fetch%20Example&ext=tsx
import {useEffect, useState} from 'react';
import {ActivityIndicator, FlatList, Text, View} from 'react-native';

type Movie = {
  id: string;
  title: string;
  releaseYear: string;
};

type MoviesResponse = {
  title: string;
  description: string;
  movies: Movie[];
};

const App = () => {
  const [isLoading, setLoading] = useState(true);
  const [data, setData] = useState<Movie[]>([]);

  const getMovies = async () => {
    try {
      const response = await fetch('https://reactnative.dev/movies.json');
      const json = (await response.json()) as MoviesResponse;
      setData(json.movies);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    getMovies();
  }, []);

  return (
    <View style={{flex: 1, padding: 24}}>
      {isLoading ? (
        <ActivityIndicator />
      ) : (
        <FlatList
          data={data}
          keyExtractor={({id}) => id}
          renderItem={({item}) => (
            <Text>
              {item.title}, {item.releaseYear}
            </Text>
          )}
        />
      )}
    </View>
  );
};

export default App;
```

</TabItem>
</Tabs>

:::info
默认情况下，iOS 强制执行应用传输安全（ATS）策略，要求所有 HTTP 连接使用 HTTPS。如果需要从明文 URL（以 `http` 开头）获取数据，必须在 `Info.plist` 文件中通过 [`NSAppTransportSecurity`](https://developer.apple.com/documentation/bundleresources/information_property_list/nsapptransportsecurity) 配置 ATS 例外。建议仅使用 `NSExceptionDomains` 为特定域名添加例外，避免全局禁用 ATS（`NSAllowsArbitraryLoads`），因为 Apple 的 App Store 审核要求说明禁用 ATS 的理由。详情请参阅 Apple 的[防止不安全的网络连接](https://developer.apple.com/documentation/security/preventing_insecure_network_connections)文档。
:::

:::tip
在 Android 上，从 API Level 28 开始，明文流量默认也会被阻止。可以通过在应用清单文件中设置 [`android:usesCleartextTraffic`](https://developer.android.com/guide/topics/manifest/application-element#usesCleartextTraffic) 来覆盖此行为。
:::

## Use Other Network Libraries

[XMLHttpRequest API](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) is built into React Native. This means you can use third-party libraries that depend on it, such as [frisbee](https://github.com/niftylettuce/frisbee) or [axios](https://github.com/axios/axios), or, if you prefer, you can also use the XMLHttpRequest API directly.

```ts
const request = new XMLHttpRequest();
request.onreadystatechange = e => {
  if (request.readyState !== 4) {
    return;
  }

  if (request.status === 200) {
    console.log('成功', request.responseText);
  } else {
    console.warn('错误');
  }
};

request.open('GET', 'https://mywebsite.com/endpoint/');
request.send();
```

:::warning[注意]
XMLHttpRequest 的安全模型与 web 不同，因为原生应用中没有 [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) 的概念。
:::

## WebSocket 支持

React Native 也支持 [WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)，这是一种通过单个 TCP 连接提供全双工通信通道的协议。

```ts
const ws = new WebSocket('ws://host.com/path');

ws.onopen = () => {
  // 连接已打开
  ws.send('something'); // 发送消息
};

ws.onmessage = e => {
  // 收到了一条消息
  console.log(e.data);
};

ws.onerror = e => {
  // 发生了错误
  console.log(e.message);
};

ws.onclose = e => {
  // 连接已关闭
  console.log(e.code, e.reason);
};
```

## `fetch` 和基于 cookie 的身份验证的已知问题

以下选项目前在 `fetch` 中无法正常工作

- `redirect:manual`

* 在 Android 上，名称相同的请求头最终只会保留最新的一个。临时解决方案请参阅：https://github.com/react/react-native/issues/18837#issuecomment-398779994。
* 基于 Cookie 的身份验证目前不稳定。你可以在此查看已报告的问题：https://github.com/react/react-native/issues/23185
* 至少在 iOS 上，通过 `302` 重定向时，如果存在 `Set-Cookie` 请求头，Cookie 将无法正确设置。由于无法手动处理重定向，如果重定向由会话过期导致，可能会造成无限请求。

## 在 Android 上使用 OkHttp 5

从 React Native 0.89.1 开始，你可以将 OkHttp 5 添加到 `android/app/build.gradle`，在 Android 应用中使用它：

```groovy
// android/app/build.gradle
dependencies {
  implementation("com.squareup.okhttp3:okhttp:5.5.1")
}
```

如果应用或某个依赖库使用了 `JavaNetCookieJar` 或 `JavaNetAuthenticator`，还需要添加相同版本的 `okhttp-urlconnection`：

```groovy
// android/app/build.gradle
dependencies {
  implementation("com.squareup.okhttp3:okhttp-urlconnection:5.5.1")
}
```

`react-android` 依赖 OkHttp 4 版的 `okhttp-urlconnection`，React Native 并未使用它，而且该版本与 OkHttp 5 不兼容。如果想从应用中移除它，可以在 `react-android` 以及其他引入它的依赖中将其排除：

```groovy
// android/app/build.gradle
dependencies {
  implementation("com.facebook.react:react-android") {
    exclude group: "com.squareup.okhttp3", module: "okhttp-urlconnection"
  }
}
```

## 在 iOS 上配置 NSURLSession

对于某些应用，可能需要为在 iOS 上运行的 React Native 应用中的网络请求所使用的底层 `NSURLSession` 提供自定义的 `NSURLSessionConfiguration`。例如，可能需要为来自应用的所有网络请求设置自定义的 user agent 字符串，或者向 `NSURLSession` 提供一个临时的 `NSURLSessionConfiguration`。函数 `RCTSetCustomNSURLSessionConfigurationProvider` 允许进行此类自定义。记得在调用 `RCTSetCustomNSURLSessionConfigurationProvider` 的文件中添加以下导入：

```objectivec
#import <React/RCTHTTPRequestHandler.h>
```

`RCTSetCustomNSURLSessionConfigurationProvider` 应在应用生命周期的早期调用，以便 React 需要时可以立即使用。

对于使用 UIScene 生命周期的应用，请在启动 React Native 之前，从 `scene:willConnectToSession:options:` 中调用它：

```objectivec
- (void)scene:(UIScene *)scene
    willConnectToSession:(UISceneSession *)session
                 options:(UISceneConnectionOptions *)connectionOptions
{
  RCTSetCustomNSURLSessionConfigurationProvider(^NSURLSessionConfiguration *{
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    // configure the session
    return configuration;
  });

  // set up React Native
}
```

对于未使用 UIScene 生命周期的应用，请在启动 React Native 之前，从 `application:didFinishLaunchingWithOptions:` 中调用它：

```objectivec
-(void)application:(__unused UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

  // 设置 RCTSetCustomNSURLSessionConfigurationProvider
  RCTSetCustomNSURLSessionConfigurationProvider(^NSURLSessionConfiguration *{
     NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
     // 配置会话
     return configuration;
  });

  // 设置 React
  _bridge = [[RCTBridge alloc] initWithDelegate:self launchOptions:launchOptions];
}
```
