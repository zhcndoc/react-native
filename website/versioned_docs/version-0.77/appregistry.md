---
id: appregistry
title: AppRegistry
---

<div className="banner-native-code-required">
  <h3>需要原生代码的项目</h3>
  <p>如果您使用的是托管的 Expo 工作流，则只有一个入口组件注册到 <code>AppRegistry</code>，并且它是自动处理的（或通过 <a href="https://docs.expo.dev/versions/latest/sdk/register-root-component/">registerRootComponent</a>）。您不需要使用此 API。</p>
</div>

`AppRegistry` 是运行所有 React Native 应用的 JS 入口点。应用根组件应通过 `AppRegistry.registerComponent` 注册自己，然后原生系统可以加载应用的 bundle，并在准备就绪时通过调用 `AppRegistry.runApplication` 实际运行应用。

```tsx
import {Text, AppRegistry} from 'react-native';

const App = () => (
  <View>
    <Text>App1</Text>
  </View>
);

AppRegistry.registerComponent('Appname', () => App);
```

当视图应该被销毁时要“停止”应用，请使用传递给 `runApplication` 的 tag 调用 `AppRegistry.unmountApplicationComponentAtRootTag`。这两个方法应该始终成对使用。

`AppRegistry` 应该在 `require` 序列的早期被要求，以确保在要求其他模块之前设置好 JS 执行环境。

---

# 参考

## 方法

### `getAppKeys()`

```tsx
static getAppKeys(): string[];
```

返回一个字符串数组。

---

### `getRegistry()`

```tsx
static getRegistry(): {sections: string[]; runnables: Runnable[]};
```

返回一个 [Registry](appregistry#registry) 对象。

---

### `getRunnable()`

```tsx
static getRunnable(appKey: string): : Runnable | undefined;
```

返回一个 [Runnable](appregistry#runnable) 对象。

**参数：**

| Name                                                        | Type   |
| ----------------------------------------------------------- | ------ |
| appKey <div className="label basic required">必需</div> | string |

---

### `getSectionKeys()`

```tsx
static getSectionKeys(): string[];
```

返回一个字符串数组。

---

### `getSections()`

```tsx
static getSections(): Record<string, Runnable>;
```

返回一个 [Runnables](appregistry#runnables) 对象。

---

### `registerCancellableHeadlessTask()`

```tsx
static registerCancellableHeadlessTask(
  taskKey: string,
  taskProvider: TaskProvider,
  taskCancelProvider: TaskCancelProvider,
);
```

注册一个可取消的 headless 任务。headless 任务是一段没有 UI 运行的代码。

**参数：**

| Name                                                                                  | Type                                                 | Description                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| taskKey<br/><div className="label basic required two-lines">必需</div>            | string                                               | 调用 startHeadlessTask 时使用的此任务实例的原生 ID。                                                                                                                                               |
| taskProvider<br/><div className="label basic required two-lines">必需</div>       | [TaskProvider](appregistry#taskprovider)             | 一个返回 promise 的函数，它将从原生端传递的一些数据作为唯一参数。当 promise 被 resolved 或 rejected 时，原生端会获知此事件，并可能决定销毁 JS 上下文。 |
| taskCancelProvider<br/><div className="label basic required two-lines">必需</div> | [TaskCancelProvider](appregistry#taskcancelprovider) | 一个返回 void 的函数，不接受参数；当请求取消时，taskProvider 执行的函数应该清理并尽快返回。                                                                    |

---

### `registerComponent()`

```tsx
static registerComponent(
  appKey: string,
  getComponentFunc: ComponentProvider,
  section?: boolean,
): string;
```

**参数：**

| Name                                                                   | Type              |
| ---------------------------------------------------------------------- | ----------------- |
| appKey <div className="label basic required">必需</div>            | string            |
| componentProvider <div className="label basic required">必需</div> | ComponentProvider |
| section                                                                | boolean           |

---

### `registerConfig()`

```tsx
static registerConfig(config: AppConfig[]);
```

**参数：**

| Name                                                        | Type                                 |
| ----------------------------------------------------------- | ------------------------------------ |
| config <div className="label basic required">必需</div> | [AppConfig](appregistry#appconfig)[] |

---

### `registerHeadlessTask()`

```tsx
static registerHeadlessTask(
  taskKey: string,
  taskProvider: TaskProvider,
);
```

注册一个 headless 任务。headless 任务是一段没有 UI 运行的代码。

这是一种在应用处于后台时在 JavaScript 中运行任务的方法。例如，它可用于同步最新数据、处理推送通知或播放音乐。

**参数：**

| Name                                                                        | Type                                     | Description                                                                                                                                                                                                                         |
| --------------------------------------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| taskKey <div className="label basic required two-lines">必需</div>      | string                                   | 调用 startHeadlessTask 时使用的此任务实例的原生 ID。                                                                                                                                               |
| taskProvider <div className="label basic required two-lines">必需</div> | [TaskProvider](appregistry#taskprovider) | 一个返回 promise 的函数，它将从原生端传递的一些数据作为唯一参数。当 promise 被 resolved 或 rejected 时，原生端会获知此事件，并可能决定销毁 JS 上下文。 |

---

### `registerRunnable()`

```tsx
static registerRunnable(appKey: string, func: Runnable): string;
```

**参数：**

| Name                                                        | Type     |
| ----------------------------------------------------------- | -------- |
| appKey <div className="label basic required">必需</div> | string   |
| run <div className="label basic required">必需</div>    | function |

---

### `registerSection()`

```tsx
static registerSection(
  appKey: string,
  component: ComponentProvider,
);
```

**参数：**

| Name                                                           | Type              |
| -------------------------------------------------------------- | ----------------- |
| appKey <div className="label basic required">必需</div>    | string            |
| component <div className="label basic required">必需</div> | ComponentProvider |

---

### `runApplication()`

```tsx
static runApplication(appKey: string, appParameters: any): void;
```

加载 JavaScript bundle 并运行应用。

**参数：**

| Name                                                               | Type   |
| ------------------------------------------------------------------ | ------ |
| appKey <div className="label basic required">必需</div>        | string |
| appParameters <div className="label basic required">必需</div> | any    |

---

### `setComponentProviderInstrumentationHook()`

```tsx
static setComponentProviderInstrumentationHook(
  hook: ComponentProviderInstrumentationHook,
);
```

**参数：**

| Name                                                      | Type     |
| --------------------------------------------------------- | -------- |
| hook <div className="label basic required">必需</div> | function |

有效的 `hook` 函数接受以下内容作为参数：

| Name                                                                         | Type               |
| ---------------------------------------------------------------------------- | -------------------------------------------------- |
| component <div className="label basic required">必填</div> | [ComponentProvider](appregistry#componentprovider) |
| scopedPerformanceLogger <div className="label basic required">必需</div> | IPerformanceLogger |

该函数还必须返回一个 React Component。

---

### `setWrapperComponentProvider()`

```tsx
static setWrapperComponentProvider(
  provider: WrapperComponentProvider,
);
```

**参数：**

| Name                                                          | Type              |
| ------------------------------------------------------------- | ---------------------------------------------------------------- |
| provider <div className="label basic required">必填</div> | [WrapperComponentProvider](appregistry#wrappercomponentprovider) |

---

### `startHeadlessTask()`

```tsx
static startHeadlessTask(
  taskId: number,
  taskKey: string,
  data: any,
);
```

仅从原生代码调用。启动一个 headless 任务。

**参数：**

| Name                                                         | Type   | Description                                                          |
| ------------------------------------------------------------ | ------ | -------------------------------------------------------------------- |
| taskId <div className="label basic required">必需</div>  | number | 此任务实例的原生 ID，用于跟踪其执行。 |
| taskKey <div className="label basic required">必需</div> | string | 要启动的任务的键。                                       |
| data <div className="label basic required">必需</div>    | any    | 传递给任务的数据。                                        |

---

### `unmountApplicationComponentAtRootTag()`

```tsx
static unmountApplicationComponentAtRootTag(rootTag: number);
```

当视图应该被销毁时停止应用。

**参数：**

| Name                                                         | Type   |
| ------------------------------------------------------------ | ------ |
| rootTag <div className="label basic required">必需</div> | number |

## 类型定义

### AppConfig

用于 `registerConfig` 方法的应用配置。

| 类型   |
| ------ |
| object |

**属性：**

| 名称                                                        | 类型              |
| ----------------------------------------------------------- | ----------------- |
| appKey <div className="label basic required">必填</div> | string            |
| component                                                   | ComponentProvider |
| run                                                         | function          |
| section                                                     | boolean           |

> **注意：** 每个配置都应设置 `component` 或 `run` 函数。

### AppParameters

传给 [`Runnable`](appregistry#runnable) 和 [`WrapperComponentProvider`](appregistry#wrappercomponentprovider) 的对象。

| 类型   |
| ------ |
| object |

**属性：**

| Name         | Type               |
| ------------ | ------------------ |
| initialProps | object             |
| rootTag      | [RootTag](roottag) |

### ComponentProvider

返回 React 组件的函数。

| 类型   |
| -------- |
| function |

### Registry

| 类型   |
| ------ |
| object |

**属性：**

| 名称      | 类型                                       |
| --------- | ------------------------------------------ |
| runnables | [Runnables](appregistry#runnable) 数组 |
| sections  | 字符串数组                           |

### Runnable

| 类型   |
| ------ |
| object |

**属性：**

| 名称      | 类型              |
| --------- | -------------------------------------------------- |
| component | [ComponentProvider](appregistry#componentprovider) |
| run       | function          |

### Runnables

一个对象，其键为 `appKey`，值为 [`Runnable`](appregistry#runnable) 类型。

| 类型   |
| ------ |
| object |

### Task

`Task` 是一个函数，接受任何数据作为参数，并返回一个解析为 `undefined` 的 Promise。

| 类型     |
| -------- |
| function |

### TaskCanceller

`TaskCanceller` 是一个不接受参数且返回 void 的函数。

| 类型     |
| -------- |
| function |

### TaskCancelProvider

有效的 `TaskCancelProvider` 是一个返回 [`TaskCanceller`](appregistry#taskcanceller) 的函数。

| 类型     |
| -------- |
| function |

### TaskProvider

有效的 `TaskProvider` 是一个返回 [`Task`](appregistry#task) 的函数。

| 类型     |
| -------- |
| function |

### WrapperComponentProvider

返回 React 组件的函数，该组件用于包裹根组件。

| 类型   |
| -------- |
| function |

**参数：**

| Name                                                               | Type                                       | Description                                       |
| ------------------------------------------------------------------ | ------------------------------------------ | ------------------------------------------------- |
| appParameters <div className="label basic required">必填</div> | [AppParameters](appregistry#appparameters) | 正在渲染的应用的参数。 |
