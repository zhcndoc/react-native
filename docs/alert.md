---
id: alert
title: Alert
---

使用指定的标题和消息启动一个警告对话框。

你也可以提供一个按钮列表。点击任意按钮都会触发相应的 `onPress` 回调并关闭警告。默认情况下，唯一的按钮是一个 `'OK'` 按钮。

这是一个同时适用于 Android 和 iOS 的 API，并且可以显示静态警告。用于提示用户输入一些信息的警告仅在 iOS 上可用。

## 示例

```SnackPlayer name=Alert%20Example&supportedPlatforms=ios,android
import {StyleSheet, Button, Alert} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const createTwoButtonAlert = () =>
    Alert.alert('Alert Title', 'My Alert Msg', [
      {
        text: 'Cancel',
        onPress: () => console.log('Cancel Pressed'),
        style: 'cancel',
      },
      {text: 'OK', onPress: () => console.log('OK Pressed')},
    ]);

  const createThreeButtonAlert = () =>
    Alert.alert('Alert Title', 'My Alert Msg', [
      {
        text: 'Ask me later',
        onPress: () => console.log('Ask me later pressed'),
      },
      {
        text: 'Cancel',
        onPress: () => console.log('Cancel Pressed'),
        style: 'cancel',
      },
      {text: 'OK', onPress: () => console.log('OK Pressed')},
    ]);

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Button title={'2-Button Alert'} onPress={createTwoButtonAlert} />
        <Button title={'3-Button Alert'} onPress={createThreeButtonAlert} />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'space-around',
    alignItems: 'center',
  },
});

export default App;
```

## iOS

在 iOS 上，你可以指定任意数量的按钮。每个按钮都可以可选地指定样式，或被强调；可用选项由 [AlertButtonStyle](#alertbuttonstyle-ios) 枚举以及 [AlertButton](alert#alertbutton) 上的 `isPreferred` 字段表示。

## Android

在 Android 上最多只能指定三个按钮。Android 中有中性、负向和正向按钮的概念：

- 如果你指定一个按钮，它将是“正向”按钮（例如“OK”）
- 两个按钮表示“负向”、“正向”（例如“Cancel”、“OK”）
- 三个按钮表示“中性”、“负向”、“正向”（例如“Later”、“Cancel”、“OK”）

如果指定的按钮超过三个，则只会使用前三个，其余按钮将被忽略。

Android 上的警告可以通过点击警告框外部来关闭。默认情况下它是禁用的，可以通过提供一个可选的 [AlertOptions](alert#alertoptions) 参数并将 cancelable 属性设为 `true` 来启用，即<br/>`{cancelable: true}`。

可以通过在 `options` 参数中提供 `onDismiss` 回调属性来处理取消事件。

### 示例 <div className="label android">Android</div>

```SnackPlayer name=Alert%20Android%20Dissmissable%20Example&supportedPlatforms=android
import {StyleSheet, Button, Alert} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const showAlert = () =>
  Alert.alert(
    'Alert Title',
    'My Alert Msg',
    [
      {
        text: 'Cancel',
        onPress: () => Alert.alert('Cancel Pressed'),
        style: 'cancel',
      },
    ],
    {
      cancelable: true,
      onDismiss: () =>
        Alert.alert(
          'This alert was dismissed by tapping outside of the alert dialog.',
        ),
    },
  );

const App = () => (
  <SafeAreaProvider>
    <SafeAreaView style={styles.container}>
      <Button title="Show alert" onPress={showAlert} />
    </SafeAreaView>
  </SafeAreaProvider>
);

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

---

# 参考

## 方法

### `alert()`

```tsx
static alert (
  title: string,
  message?: string,
  buttons?: AlertButton[],
  options?: AlertOptions,
);
```

**参数：**

| 名称                                                       | 类型                               | 描述                                                             |
| ---------------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------- |
| title <div className="label basic required">Required</div> | string                             | 对话框的标题。传入 `null` 或空字符串将隐藏标题。 |
| message                                                    | string                             | 显示在对话框标题下方的可选消息。              |
| buttons                                                    | [AlertButton](alert#alertbutton)[] | 包含按钮配置的可选数组。                     |
| options                                                    | [AlertOptions](alert#alertoptions) | 可选的 Alert 配置。                                        |

---

### `prompt()` <div className="label ios">iOS</div>

```tsx
static prompt: (
  title: string,
  message?: string,
  callbackOrButtons?: ((text: string) => void) | AlertButton[],
  type?: AlertType,
  defaultValue?: string,
  keyboardType?: string,
);
```

创建并显示一个以 Alert 形式输入文本的提示框。

使用 `'login-password'` 类型时，回调函数和每个按钮的 `onPress` 接收的是一个 `{login: string, password: string}` 对象，而非字符串。

**参数：**

| 名称                                                       | 类型                                            | 描述                                                                                                                                                                                           |
| ---------------------------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| title <div className="label basic required">Required</div> | string                                          | 对话框的标题。                                                                                                                                                                                   |
| message                                                    | string                                          | 显示在文本输入框上方的可选消息。                                                                                                                                                |
| callbackOrButtons | function<hr/>[AlertButton](alert#alertbutton)[] | 如果传入函数，当用户点击“确定”时，会使用提示框的值来调用该函数<br/>`(text: string) => void`。<hr/>如果传入数组，则根据数组内容配置按钮。 |
| type                                                       | [AlertType](alert#alerttype-ios)                | 这用于配置文本输入框。                                                                                                                                                                       |
| defaultValue                                               | string                                          | 文本输入框中的默认文本。                                                                                                                                                                       |
| keyboardType                                               | string                                          | 第一个文本框的键盘类型（如果存在）。TextInput 的 [keyboardTypes](textinput#keyboardtype) 之一。                                                                                          |
| options                                                    | [AlertOptions](alert#alertoptions)              | 可选的 Alert 配置。                                                                                                                                                                      |

#### 示例

```SnackPlayer name=Alert%20Prompt&supportedPlatforms=ios&ext=tsx
import {useState} from 'react';
import {
  Alert,
  Button,
  PlatformColor,
  Pressable,
  StyleSheet,
  Text,
  View,
} from 'react-native';
import {SafeAreaProvider, SafeAreaView} from 'react-native-safe-area-context';

const TYPES = [
  'default',
  'plain-text',
  'secure-text',
  'login-password',
] as const;

type PromptType = (typeof TYPES)[number];

const KEYBOARD_TYPES = ['default', 'email-address', 'numeric', 'phone-pad'];

const App = () => {
  const [type, setType] = useState<PromptType>('plain-text');
  const [keyboardType, setKeyboardType] = useState('default');
  const [result, setResult] = useState('Nothing submitted yet.');

  const openPrompt = () =>
    Alert.prompt(
      'Prompt Title',
      'My prompt message',
      [
        {
          text: 'Cancel',
          style: 'cancel',
          onPress: () => setResult('Prompt cancelled.'),
        },
        {
          text: 'Submit',
          onPress: (value: unknown) => {
            if (type === 'login-password') {
              // For 'login-password', iOS passes an object instead of a string.
              const {login, password} = value as {
                login: string;
                password: string;
              };
              setResult(`Login: "${login}"\nPassword: "${password}"`);
            } else if (type === 'default') {
              setResult('Submitted (no input).');
            } else {
              setResult(`Text: "${value}"`);
            }
          },
        },
      ],
      type,
      undefined,
      keyboardType,
    );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text style={styles.label}>type</Text>
        <View style={styles.chips}>
          {TYPES.map(item => (
            <Chip
              key={item}
              label={item}
              selected={type === item}
              onPress={() => setType(item)}
            />
          ))}
        </View>

        <Text style={styles.label}>keyboardType</Text>
        <View style={styles.chips}>
          {KEYBOARD_TYPES.map(item => (
            <Chip
              key={item}
              label={item}
              selected={keyboardType === item}
              onPress={() => setKeyboardType(item)}
            />
          ))}
        </View>

        <Button title="Open prompt" onPress={openPrompt} />
        <Text style={styles.result}>{result}</Text>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const Chip = ({
  label,
  selected,
  onPress,
}: {
  label: string;
  selected: boolean;
  onPress: () => void;
}) => (
  <Pressable
    onPress={onPress}
    style={[styles.chip, selected && styles.chipSelected]}>
    <Text style={[styles.chipText, selected && styles.chipTextSelected]}>
      {label}
    </Text>
  </Pressable>
);

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 16,
    gap: 12,
    backgroundColor: PlatformColor('systemBackground'),
  },
  label: {
    fontWeight: 'bold',
    color: PlatformColor('label'),
  },
  chips: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 8,
  },
  chip: {
    paddingVertical: 6,
    paddingHorizontal: 12,
    borderRadius: 16,
    borderWidth: 1,
    borderColor: '#007aff',
  },
  chipSelected: {
    backgroundColor: '#007aff',
  },
  chipText: {
    color: '#007aff',
  },
  chipTextSelected: {
    color: '#fff',
  },
  result: {
    marginTop: 8,
    color: PlatformColor('label'),
  },
});

export default App;
```

---

## 类型定义

### AlertButtonStyle <div className="label ios">iOS</div>

iOS 警告按钮样式。

| Type |
| ---- |
| enum |

**常量：**

| Value           | Description               |
| --------------- | ------------------------- |
| `'default'`     | 默认按钮样式。     |
| `'cancel'`      | 取消按钮样式。      |
| `'destructive'` | 危险按钮样式。 |

#### 示例

```SnackPlayer name=Alert%20Button%20Styles&supportedPlatforms=ios&ext=tsx
import {useState} from 'react';
import {
  Alert,
  Button,
  PlatformColor,
  Pressable,
  StyleSheet,
  Switch,
  Text,
  View,
} from 'react-native';
import {SafeAreaProvider, SafeAreaView} from 'react-native-safe-area-context';

const STYLES = ['default', 'cancel', 'destructive'] as const;

type ButtonStyle = (typeof STYLES)[number];

type ButtonConfig = {
  text: string;
  style: ButtonStyle;
  isPreferred: boolean;
};

const App = () => {
  const [buttons, setButtons] = useState<ButtonConfig[]>([
    {text: 'Cancel', style: 'cancel', isPreferred: false},
    {text: 'Delete', style: 'destructive', isPreferred: false},
    {text: 'OK', style: 'default', isPreferred: true},
  ]);

  const setStyle = (index: number, style: ButtonStyle) =>
    setButtons(current =>
      current.map((button, i) => {
        if (i === index) {
          return {...button, style};
        }
        // iOS allows a single 'cancel' button.
        return style === 'cancel' && button.style === 'cancel'
          ? {...button, style: 'default'}
          : button;
      }),
    );

  const setPreferred = (index: number, isPreferred: boolean) =>
    setButtons(current =>
      current.map((button, i) => ({
        ...button,
        // iOS allows a single preferred button.
        isPreferred: i === index ? isPreferred : false,
      })),
    );

  const showAlert = () =>
    Alert.alert(
      'Alert Title',
      'My Alert Msg',
      buttons.map(({text, style, isPreferred}) => ({
        text,
        style,
        isPreferred,
        onPress: () => console.log(`${text} pressed`),
      })),
    );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        {buttons.map((button, index) => (
          <View key={button.text} style={styles.row}>
            <Text style={styles.label}>{button.text}</Text>
            <View style={styles.chips}>
              {STYLES.map(style => (
                <Pressable
                  key={style}
                  onPress={() => setStyle(index, style)}
                  style={[
                    styles.chip,
                    button.style === style && styles.chipSelected,
                  ]}>
                  <Text
                    style={[
                      styles.chipText,
                      button.style === style && styles.chipTextSelected,
                    ]}>
                    {style}
                  </Text>
                </Pressable>
              ))}
            </View>
            <View style={styles.preferred}>
              <Text style={styles.preferredText}>isPreferred</Text>
              <Switch
                value={button.isPreferred}
                onValueChange={value => setPreferred(index, value)}
              />
            </View>
          </View>
        ))}
        <Button title="Show alert" onPress={showAlert} />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 16,
    gap: 16,
    backgroundColor: PlatformColor('systemBackground'),
  },
  row: {
    gap: 8,
  },
  label: {
    fontWeight: 'bold',
    color: PlatformColor('label'),
  },
  chips: {
    flexDirection: 'row',
    gap: 8,
  },
  chip: {
    paddingVertical: 6,
    paddingHorizontal: 12,
    borderRadius: 16,
    borderWidth: 1,
    borderColor: '#007aff',
  },
  chipSelected: {
    backgroundColor: '#007aff',
  },
  chipText: {
    color: '#007aff',
  },
  chipTextSelected: {
    color: '#fff',
  },
  preferred: {
    flexDirection: 'row',
    alignItems: 'center',
    gap: 8,
  },
  preferredText: {
    color: PlatformColor('label'),
  },
});

export default App;
```

---

### AlertType <div className="label ios">iOS</div>

iOS 警告类型。

| Type |
| ---- |
| enum |

**常量：**

| Value              | Description                  |
| ------------------ | ---------------------------- |
| `'default'`        | 不带输入框的默认警告 |
| `'plain-text'`     | 纯文本输入警告       |
| `'secure-text'`    | 安全文本输入警告      |
| `'login-password'` | 登录和密码警告     |

---

### AlertButton

描述警告中按钮配置的对象。

| Type             |
| ---------------- |
| array of objects |

**对象属性：**

| Name                                             | Type                                           | Description                                                                    |
| ------------------------------------------------ | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| text                                             | string                                         | 按钮标签。                                                                  |
| onPress | function | 按下按钮时调用的回调函数。对于 `login-password` 类型的提示框，它会收到 `{login, password}`。 |
| style <div className="label ios">iOS</div>       | [AlertButtonStyle](alert#alertbuttonstyle-ios) | 按钮样式，在 Android 上此属性将被忽略。                        |
| isPreferred <div className="label ios">iOS</div> | boolean                                        | 按钮是否应被强调，在 Android 上此属性将被忽略。 |

---

### AlertOptions

| Type   |
| ------ |
| object |

**属性：**

| Name                                                    | Type     | Description                                                                                                               |
| ------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------- |
| cancelable <div className="label android">Android</div> | boolean  | 定义是否可以通过点击警告框外部来关闭警告。                                                    |
| userInterfaceStyle <div className="label ios">iOS</div> | string   | 警告使用的界面样式，可以设置为 `light` 或 `dark`，否则将使用默认系统样式。 |
| onDismiss <div className="label android">Android</div>  | function | 警告被关闭时触发的回调函数。                                                                    |
