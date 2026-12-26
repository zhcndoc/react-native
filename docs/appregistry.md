---
id: appregistry
title: AppRegistry
---

<div className="banner-native-code-required">
  <h3>Project with Native Code Required</h3>
  <p>If you are using the managed Expo workflow there is only ever one entry component registered with <code>AppRegistry</code> and it is handled automatically (or through <a href="https://docs.expo.dev/versions/latest/sdk/expo/#registerrootcomponentcomponent">registerRootComponent</a>). You do not need to use this API.</p>
</div>

`AppRegistry` is the JS entry point to running all React Native apps. App root components should register themselves with `AppRegistry.registerComponent`, then the native system can load the bundle for the app and then actually run the app when it's ready by invoking `AppRegistry.runApplication`.

```tsx
import {Text, AppRegistry} from 'react-native';

const App = () => (
  <View>
    <Text>App1</Text>
  </View>
);

AppRegistry.registerComponent('Appname', () => App);
```

To "stop" an application when a view should be destroyed, call `AppRegistry.unmountApplicationComponentAtRootTag` with the tag that was passed into `runApplication`. These should always be used as a pair.

`AppRegistry` should be required early in the `require` sequence to make sure the JS execution environment is setup before other modules are required.

---

# Reference

## Methods

### `getAppKeys()`

```tsx
static getAppKeys(): string[];
```

Returns an array of strings.

---

### `getRegistry()`

```tsx
static getRegistry(): {sections: string[]; runnables: Runnable[]};
```

Returns a [Registry](appregistry#registry) object.

---

### `getRunnable()`

```tsx
static getRunnable(appKey: string): : Runnable | undefined;
```

Returns a [Runnable](appregistry#runnable) object.

**Parameters:**

| Name                                                        | Type   |
| ----------------------------------------------------------- | ------ |
| appKey <div className="label basic required">Required</div> | string |

---

### `getSectionKeys()`

```tsx
static getSectionKeys(): string[];
```

Returns an array of strings.

---

### `getSections()`

```tsx
static getSections(): Record<string, Runnable>;
```

Returns a [Runnables](appregistry#runnables) object.

---

### `registerCancellableHeadlessTask()`

```tsx
static registerCancellableHeadlessTask(
  taskKey: string,
  taskProvider: TaskProvider,
  taskCancelProvider: TaskCancelProvider,
);
```

Register a headless task which can be cancelled. A headless task is a bit of code that runs without a UI.

**Parameters:**

| Name                                                                                  | Type                                                 | Description                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| taskKey<br/><div className="label basic required two-lines">Required</div>            | string                                               | The native id for this task instance that was used when startHeadlessTask was called.                                                                                                                                               |
| taskProvider<br/><div className="label basic required two-lines">Required</div>       | [TaskProvider](appregistry#taskprovider)             | A promise returning function that takes some data passed from the native side as the only argument. When the promise is resolved or rejected the native side is notified of this event and it may decide to destroy the JS context. |
| taskCancelProvider<br/><div className="label basic required two-lines">Required</div> | [TaskCancelProvider](appregistry#taskcancelprovider) | a void returning function that takes no arguments; when a cancellation is requested, the function being executed by taskProvider should wrap up and return ASAP.                                                                    |

---

### `registerComponent()`

```tsx
static registerComponent(
  appKey: string,
  componentProvider: ComponentProvider,
  rootConfigOrDeprecatedSection?: RootConfig | boolean,
): string;
```

为指定的应用键注册根组件。随后，原生系统可以使用同一个键调用 `runApplication` 来运行应用。

**Parameters:**

| Name                                                                   | Type                                                     | Description                                                                                     |
| ---------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| appKey <div className="label basic required">必填</div> | string | 用于运行应用的键。 |
| componentProvider <div className="label basic required">必填</div> | ComponentProvider | 返回根组件的函数。 |
| rootConfigOrDeprecatedSection | [RootConfig](appregistry#rootconfig) <br/>或<br/>boolean | 为此应用创建的 React 根节点的配置选项。未指定的选项保留默认值。 |

例如，要将未捕获的渲染错误发送到自己的错误报告服务：

```tsx
AppRegistry.registerComponent('Appname', () => App, {
  onUncaughtError(error, errorInfo) {
    reportError(error, errorInfo.componentStack);
  },
});
```

:::warning[Deprecated]
通过将布尔值作为第三个参数来注册分区的方式已弃用，并会记录警告。请改用 [`registerSection()`](appregistry#registersection)。
:::

---

### `registerConfig()`

```tsx
static registerConfig(config: AppConfig[]);
```

**Parameters:**

| Name                                                        | Type                                 |
| ----------------------------------------------------------- | ------------------------------------ |
| config <div className="label basic required">Required</div> | [AppConfig](appregistry#appconfig)[] |

---

### `registerHeadlessTask()`

```tsx
static registerHeadlessTask(
  taskKey: string,
  taskProvider: TaskProvider,
);
```

Register a headless task. A headless task is a bit of code that runs without a UI.

This is a way to run tasks in JavaScript while your app is in the background. It can be used, for example, to sync fresh data, handle push notifications, or play music.

**Parameters:**

| Name                                                                        | Type                                     | Description                                                                                                                                                                                                                         |
| --------------------------------------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| taskKey <div className="label basic required two-lines">Required</div>      | string                                   | The native id for this task instance that was used when startHeadlessTask was called.                                                                                                                                               |
| taskProvider <div className="label basic required two-lines">Required</div> | [TaskProvider](appregistry#taskprovider) | A promise returning function that takes some data passed from the native side as the only argument. When the promise is resolved or rejected the native side is notified of this event and it may decide to destroy the JS context. |

---

### `registerRunnable()`

```tsx
static registerRunnable(appKey: string, func: Runnable): string;
```

**Parameters:**

| Name                                                        | Type     |
| ----------------------------------------------------------- | -------- |
| appKey <div className="label basic required">Required</div> | string   |
| run <div className="label basic required">Required</div>    | function |

---

### `registerSection()`

```tsx
static registerSection(
  appKey: string,
  component: ComponentProvider,
  renderRootOptions?: RootConfig,
);
```

将组件注册为可导航的分区。

**Parameters:**

| Name                                                           | Type                                 |
| -------------------------------------------------------------- | ------------------------------------ |
| appKey <div className="label basic required">必填</div>    | string                               |
| component <div className="label basic required">必填</div> | ComponentProvider                    |
| renderRootOptions                                              | [RootConfig](appregistry#rootconfig) |

---

### `runApplication()`

```tsx
static runApplication(appKey: string, appParameters: any): void;
```

Loads the JavaScript bundle and runs the app.

**Parameters:**

| Name                                                               | Type   |
| ------------------------------------------------------------------ | ------ |
| appKey <div className="label basic required">Required</div>        | string |
| appParameters <div className="label basic required">Required</div> | any    |

---

### `setComponentProviderInstrumentationHook()`

```tsx
static setComponentProviderInstrumentationHook(
  hook: ComponentProviderInstrumentationHook,
);
```

**Parameters:**

| Name                                                      | Type     |
| --------------------------------------------------------- | -------- |
| hook <div className="label basic required">Required</div> | function |

A valid `hook` function accepts the following as arguments:

| Name                                                                         | Type               |
| ---------------------------------------------------------------------------- | -------------------------------------------------- |
| component <div className="label basic required">必填</div> | [ComponentProvider](appregistry#componentprovider) |
| scopedPerformanceLogger <div className="label basic required">Required</div> | IPerformanceLogger |

The function must also return a React Component.

---

### `setWrapperComponentProvider()`

```tsx
static setWrapperComponentProvider(
  provider: WrapperComponentProvider,
);
```

**Parameters:**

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

Only called from native code. Starts a headless task.

**Parameters:**

| Name                                                         | Type   | Description                                                          |
| ------------------------------------------------------------ | ------ | -------------------------------------------------------------------- |
| taskId <div className="label basic required">Required</div>  | number | The native id for this task instance to keep track of its execution. |
| taskKey <div className="label basic required">Required</div> | string | The key for the task to start.                                       |
| data <div className="label basic required">Required</div>    | any    | The data to pass to the task.                                        |

---

### `unmountApplicationComponentAtRootTag()`

```tsx
static unmountApplicationComponentAtRootTag(rootTag: number);
```

Stops an application when a view should be destroyed.

**Parameters:**

| Name                                                         | Type   |
| ------------------------------------------------------------ | ------ |
| rootTag <div className="label basic required">Required</div> | number |

## Type Definitions

### AppConfig

Application configuration for the `registerConfig` method.

| Type   |
| ------ |
| object |

**Properties:**

| Name                                                        | Type                                               |
| ----------------------------------------------------------- | -------------------------------------------------- |
| appKey <div className="label basic required">必填</div> | string                                             |
| component                                                   | [ComponentProvider](appregistry#componentprovider) |
| run                                                         | function                                           |
| section                                                     | boolean                                            |
| renderRootOptions                                           | [RootConfig](appregistry#rootconfig)               |

:::note
每个配置都应设置 `component` 或 `run` 函数。`renderRootOptions` 仅对设置了 `component` 的配置生效。
:::

### AppParameters

传给 [`Runnable`](appregistry#runnable) 和 [`WrapperComponentProvider`](appregistry#wrappercomponentprovider) 的对象。

| Type   |
| ------ |
| object |

**Properties:**

| Name         | Type               |
| ------------ | ------------------ |
| initialProps | object             |
| rootTag      | [RootTag](roottag) |

### ComponentProvider

返回 React 组件的函数。

| Type     |
| -------- |
| function |

### Registry

| Type   |
| ------ |
| object |

**Properties:**

| Name      | Type                                       |
| --------- | ------------------------------------------ |
| runnables | array of [Runnables](appregistry#runnable) |
| sections  | array of strings                           |

### RootConfig

React Native 运行已注册的组件时，会创建一个 React 根节点。这些选项用于配置该根节点，对应于 React 的 [`createRoot`](https://react.dev/reference/react-dom/client/createRoot#parameters) 中的 `identifierPrefix` 和错误处理选项。如果不提供某个选项，React Native 会使用其默认值。

| Type   |
| ------ |
| object |

**Properties:**

| Name               | Type     | Description                                                                                                                                                                                      |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| onUncaughtError | function | 当抛出的错误未被错误边界捕获时调用。接收错误和一个包含 `componentStack` 的对象。默认情况下，React Native 会将此错误报告为致命异常。 |
| onCaughtError | function | 当错误边界捕获错误时调用。接收错误和一个包含 `componentStack` 和 `errorBoundary` 的对象。默认情况下，React Native 会将此错误报告为非致命异常。 |
| onRecoverableError | function | 当 React 自动从错误中恢复时调用。接收错误和一个包含 `componentStack` 的对象。默认情况下，React Native 会将此错误记录为警告。 |
| identifierPrefix | string | [`useId`](https://react.dev/reference/react/useId) 生成的 ID 的前缀。可用于避免同时运行多个根节点时出现 ID 冲突。默认为空字符串。 |

:::note
自定义处理函数会替换默认处理函数。例如，如果提供了 `onUncaughtError`，React Native 就不会再将未捕获的错误报告为致命异常，因此这些错误不会显示在 LogBox 中。你的处理函数负责报告这些错误。
:::

### Runnable

| Type   |
| ------ |
| object |

**Properties:**

| Name      | Type              |
| --------- | -------------------------------------------------- |
| component | [ComponentProvider](appregistry#componentprovider) |
| run       | function          |

### Runnables

An object with key of `appKey` and value of type of [`Runnable`](appregistry#runnable).

| Type   |
| ------ |
| object |

### Task

A `Task` is a function that accepts any data as argument and returns a Promise that resolves to `undefined`.

| Type     |
| -------- |
| function |

### TaskCanceller

A `TaskCanceller` is a function that accepts no argument and returns void.

| Type     |
| -------- |
| function |

### TaskCancelProvider

A valid `TaskCancelProvider` is a function that returns a [`TaskCanceller`](appregistry#taskcanceller).

| Type     |
| -------- |
| function |

### TaskProvider

A valid `TaskProvider` is a function that returns a [`Task`](appregistry#task).

| Type     |
| -------- |
| function |

### WrapperComponentProvider

返回 React 组件的函数，该组件用于包裹根组件。

| Type     |
| -------- |
| function |

**Parameters:**

| Name          | Type                                       | Description                                                 |
| ------------- | ------------------------------------------ | ----------------------------------------------------------- |
| appParameters | [AppParameters](appregistry#appparameters) | 正在渲染的应用的参数。 |
| appKey | string | 注册正在渲染的应用时所用的键。 |
