---
id: textinput
title: TextInput
---

一个基础组件，用于通过键盘在应用中输入文本。Props 提供了多种功能的可配置性，例如自动更正、自动大写、占位符文本，以及不同的键盘类型，例如数字键盘。

最基本的用法是放置一个 `TextInput`，并订阅 `onChangeText` 事件来读取用户输入。也可以订阅其他事件，例如 `onSubmitEditing` 和 `onFocus`。一个最小示例如下：

```SnackPlayer name=TextInput%20Example
import {useState} from 'react';
import {StyleSheet, TextInput} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const TextInputExample = () => {
  const [text, onChangeText] = useState('Useless Text');
  const [number, onChangeNumber] = useState('');

  return (
    <SafeAreaProvider>
      <SafeAreaView>
        <TextInput
          style={styles.input}
          onChangeText={onChangeText}
          value={text}
        />
        <TextInput
          style={styles.input}
          onChangeText={onChangeNumber}
          value={number}
          placeholder="useless placeholder"
          keyboardType="numeric"
        />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  input: {
    height: 40,
    margin: 12,
    borderWidth: 1,
    padding: 10,
  },
});

export default TextInputExample;
```

原生元素提供了两个方法：`.focus()` 和 `.blur()`，可用于以编程方式让 TextInput 获得焦点或失去焦点。

请注意，某些 Props 仅在 `multiline={true/false}` 时可用：

```SnackPlayer name=Multiline%20TextInput%20Example
import {useState} from 'react';
import {TextInput, StyleSheet} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const MultilineTextInputExample = () => {
  const [value, onChangeText] = useState('Useless Multiline Placeholder');

  // 如果你在文本框中输入某个颜色，
  // 背景将会变成那个颜色。
  return (
    <SafeAreaProvider>
      <SafeAreaView
        style={{
          flex: 1,
          backgroundColor: value.toLowerCase(),
        }}>
        <TextInput
          editable
          multiline
          numberOfLines={4}
          maxLength={40}
          onChangeText={text => onChangeText(text)}
          value={value}
          style={styles.textInput}
        />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  textInput: {
    padding: 10,
    borderColor: '#000',
    borderWidth: 1,
    margin: 12,
  },
});

export default MultilineTextInputExample;
```

`TextInput` 默认在其视图底部带有一条边框。该边框的内边距由系统提供的背景图片设置，且无法更改。避免这一问题的办法，要么不要显式设置高度，此时系统会负责在正确位置显示边框；要么通过将 `underlineColorAndroid` 设置为透明来隐藏边框。

请注意，在 Android 上，对输入框执行文本选择可能会将应用的 `windowSoftInputMode` 参数改为 `adjustResize`。这可能会导致在键盘激活时，具有 `position: 'absolute'` 的组件出现问题。要避免这种行为，可以在 `AndroidManifest.xml` 中显式指定 `windowSoftInputMode`（ https://developer.android.com/guide/topics/manifest/activity-element.html ），或者使用原生代码以编程方式控制该参数。

---

# 参考

## Props

### [View Props](view.md#props)

继承自 [View Props](view.md#props)。

---

### `allowFontScaling`

指定字体是否应缩放以遵循文字大小无障碍设置。默认值为 `true`。

| 类型 |
| ---- |
| bool |

---

### `autoCapitalize`

告诉 `TextInput` 自动将某些字符大写。该属性不受某些键盘类型支持，例如 `name-phone-pad`。

- `characters`：所有字符。
- `words`：每个单词的首字母。
- `sentences`：每个句子的首字母（_默认_）。
- `none`：不自动将任何内容大写。

| 类型                                             |
| ------------------------------------------------ |
| enum('none', 'sentences', 'words', 'characters') |

---

### `autoComplete`

为系统指定自动完成提示，以便它可以提供自动填充。在 Android 上，系统会始终尝试使用启发式方法识别内容类型来提供自动填充。要禁用自动完成，请将 `autoComplete` 设置为 `off`。

以下值可跨平台使用：

- `additional-name`
- `address-line1`
- `address-line2`
- `birthdate-day`（iOS 17+）
- `birthdate-full`（iOS 17+）
- `birthdate-month`（iOS 17+）
- `birthdate-year`（iOS 17+）
- `cc-csc`（iOS 17+）
- `cc-exp`（iOS 17+）
- `cc-exp-day`（iOS 17+）
- `cc-exp-month`（iOS 17+）
- `cc-exp-year`（iOS 17+）
- `cc-number`
- `country`
- `current-password`
- `email`
- `family-name`
- `given-name`
- `honorific-prefix`
- `honorific-suffix`
- `name`
- `new-password`
- `off`
- `one-time-code`
- `postal-code`
- `street-address`
- `tel`
- `username`

<div className="label basic ios">iOS</div>

以下值仅适用于 iOS：

- `cc-family-name`（iOS 17+）
- `cc-given-name`（iOS 17+）
- `cc-middle-name`（iOS 17+）
- `cc-name`（iOS 17+）
- `cc-type`（iOS 17+）
- `nickname`
- `organization`
- `organization-title`
- `url`

<div className="label basic android">Android</div>

以下值仅适用于 Android：

- `2fa-app-otp`
- `email-otp`
- `flight-confirmation-code`
- `flight-number`
- `gift-card-number`
- `gift-card-pin`
- `gender`
- `loyalty-account-number`
- `name-family`
- `name-given`
- `name-middle`
- `name-middle-initial`
- `name-prefix`
- `name-suffix`
- `password`
- `password-new`
- `postal-address`
- `postal-address-country`
- `postal-address-dependent-locality`
- `postal-address-extended`
- `postal-address-extended-postal-code`
- `postal-address-locality`
- `postal-address-region`
- `postal-address-unit`
- `promo-code`
- `sms-otp`
- `tel-country-code`
- `tel-device`
- `tel-national`
- `upi-vpa`
- `username-new`
- `wifi-password`

| 类型                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enum('additional-name', 'address-line1', 'address-line2', 'birthdate-day', 'birthdate-full', 'birthdate-month', 'birthdate-year', 'cc-csc', 'cc-exp', 'cc-exp-day', 'cc-exp-month', 'cc-exp-year', 'cc-number', 'country', 'current-password', 'email', 'family-name', 'given-name', 'honorific-prefix', 'honorific-suffix', 'name', 'new-password', 'off', 'one-time-code', 'postal-code', 'street-address', 'tel', 'username', 'cc-family-name', 'cc-given-name', 'cc-middle-name', 'cc-name', 'cc-type', 'nickname', 'organization', 'organization-title', 'url', 'gender', 'name-family', 'name-given', 'name-middle', 'name-middle-initial', 'name-prefix', 'name-suffix', 'password', 'password-new', 'postal-address', 'postal-address-country', 'postal-address-extended', 'postal-address-extended-postal-code', 'postal-address-locality', 'postal-address-region', 'sms-otp', 'tel-country-code', 'tel-device', 'tel-national', 'username-new', '2fa-app-otp', 'email-otp', 'flight-confirmation-code', 'flight-number', 'gift-card-number', 'gift-card-pin', 'loyalty-account-number', 'postal-address-dependent-locality', 'postal-address-unit', 'promo-code', 'upi-vpa', 'wifi-password') |

---

### `autoCorrect`

如果为 `false`，则禁用自动更正。默认值为 `true`。

| 类型 |
| ---- |
| bool |

---

### `autoFocus`

如果为 `true`，则聚焦输入框。默认值为 `false`。

| 类型 |
| ---- |
| bool |

---

### `caretHidden`

如果为 `true`，则隐藏光标。默认值为 `false`。

| 类型 |
| ---- |
| bool |

---

### `clearButtonMode` <div className="label ios">iOS</div>

文本视图右侧何时显示清除按钮。该属性仅支持单行 TextInput 组件。默认值为 `never`。

| 类型                                                       |
| ---------------------------------------------------------- |
| enum('never', 'while-editing', 'unless-editing', 'always') |

---

### `clearTextOnFocus` <div className="label ios">iOS</div>

如果为 `true`，则在开始编辑时自动清空文本字段。

| 类型 |
| ---- |
| bool |

---

### `contextMenuHidden`

如果为 `true`，则隐藏上下文菜单。默认值为 `false`。

| 类型 |
| ---- |
| bool |

---

### `conversationContext` <div className="label ios">iOS</div>

描述用户正在回复的消息或邮件会话。iOS 键盘会根据它通过 Apple 智能提供智能回复建议。需要 iOS 18.4 或更高版本。在更早的版本中，此属性不起作用。

请在键盘出现之前设置此属性。应用发送或接收消息时，请传入一个新对象。传入 `null` 可将其清除。

`kind` 字段用于选择会话类型：

- `'message'`：聊天会话。用户轻点智能回复时，键盘会将回复内容输入到输入框中，并照常调用 `onChange` 和 `onChangeText`。
- `'mail'`：邮件会话。键盘不会将智能回复输入到输入框中。请使用 [`onInsertInputSuggestion`](#oninsertinputsuggestion-ios) 接收回复，例如据此撰写更长的回复。
- `'base'`：一般会话。

```tsx
<TextInput
  conversationContext={{
    kind: 'message',
    threadIdentifier: 'thread-1',
    selfIdentifiers: ['me'],
    responsePrimaryRecipientIdentifiers: ['maya'],
    participantNameByIdentifier: {maya: {givenName: 'Maya'}},
    entries: [
      {
        entryIdentifier: 'm1',
        senderIdentifier: 'maya',
        primaryRecipientIdentifiers: ['me'],
        sentDate: Date.now(),
        text: 'How about 7:30, or should we do 8?',
        dataKind: 'text',
        wasSentBySelf: false,
      },
    ],
  }}
/>
```

所有 `kind` 共用的字段：

| 名称 | 类型 | 描述 |
| ----------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| threadIdentifier | string | 会话的唯一 ID，在会话的整个生命周期内保持不变。 |
| selfIdentifiers | 字符串数组 | 应用用户的 ID。 |
| responsePrimaryRecipientIdentifiers | 字符串数组 | 接收回复的人员的 ID。 |
| participantNameByIdentifier | object | 将每个参与者的 ID 映射到姓名对象。所有姓名字段均为可选项，包括 `namePrefix`、`givenName`、`middleName`、`familyName`、`nameSuffix`、`nickname` 和 `phoneticRepresentation`。 |
| entries | 对象数组 | 会话中的消息。请参阅下方的条目字段。 |

`kind: 'message'` 的额外字段：

| 名称 | 类型 | 描述 |
| ------ | ---- | ----------------------------------------------------- |
| isJunk | bool | 可选。若会话属于垃圾信息（例如垃圾广告），则为 `true`。 |

`kind: 'mail'` 的额外字段：

| 名称 | 类型 | 描述 |
| ------------------------------------- | --------------- | ----------------------------------------------------- |
| responseSubject | string | 回复邮件的主题。 |
| responseHasCustomSignature | bool | 可选。如果回复中包含自定义签名，则为 `true`。 |
| responseSecondaryRecipientIdentifiers | 字符串数组 | 回复邮件的抄送和密送收件人 ID。 |

每个条目的字段：

| 名称 | 类型 | 描述 |
| ------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| entryIdentifier | string | 条目的唯一 ID。 |
| senderIdentifier | string | 发送者的 ID。 |
| primaryRecipientIdentifiers | 字符串数组 | 接收者的 ID。 |
| sentDate | number | 条目的发送时间，以毫秒为单位的 Unix 时间戳表示，例如 `Date.now()`。如果条目未提供有效数字，则会跳过该条目并发出警告。 |
| text | string | 条目的文本。 |
| replyThreadIdentifier | string | 可选。此条目所回复的条目的 `entryIdentifier`。 |
| dataKind | enum('text', 'attachment', 'other') | 仅适用于 `kind: 'message'`。条目的内容类型。 |
| wasSentBySelf | bool | 仅适用于 `kind: 'message'`。如果条目由应用用户发送，则为 `true`。 |
| kind | enum('none', 'personal', 'promotion', 'social', 'transaction', 'news') | 仅适用于 `kind: 'mail'`。邮件的类别。 |
| responseSecondaryRecipientIdentifiers | 字符串数组 | 仅适用于 `kind: 'mail'`。该条目的抄送和密送收件人 ID。 |

键盘并不总会显示智能回复。例如，在聊天会话中，输入框必须为空，且最后一条消息必须来自他人。完整条件请参阅 Apple 的指南[在消息或邮件应用中采用智能回复](https://developer.apple.com/documentation/uikit/adopting-smart-reply-in-your-messaging-or-email-app)。

| 类型 |
| -------------- |
| object, `null` |

---

### `dataDetectorTypes` <div className="label ios">iOS</div>

决定在文本输入中哪些数据类型会被转换为可点击的 URL。仅当 `multiline={true}` 且 `editable={false}` 时有效。默认情况下不检测任何数据类型。

你可以提供一种类型或多种类型的数组。

`dataDetectorTypes` 的可能值为：

- `'phoneNumber'`
- `'link'`
- `'address'`
- `'calendarEvent'`
- `'trackingNumber'`
- `'flightNumber'`
- `'lookupSuggestion'`
- `'none'`
- `'all'`

| 类型                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enum('phoneNumber', 'link', 'address', 'calendarEvent', 'trackingNumber', 'flightNumber', 'lookupSuggestion', 'none', 'all'), ,array of enum('phoneNumber', 'link', 'address', 'calendarEvent', 'trackingNumber', 'flightNumber', 'lookupSuggestion', 'none', 'all') |

---

### `defaultValue`

提供一个初始值，当用户开始输入时会发生变化。适用于你不想监听事件并更新 `value` 属性来保持受控状态同步的场景。

| 类型   |
| ------ |
| string |

---

### `disableKeyboardShortcuts` <div className="label ios">iOS</div>

如果为 `true`，则会禁用键盘快捷键（撤销/重做以及复制按钮）。

| 类型 | 默认值  |
| ---- | ------- |
| bool | `false` |

---

### `cursorColor` <div className="label android">Android</div>

提供该属性时，会设置组件中光标（或“插入符”）的颜色。不同于 `selectionColor` 的行为，光标颜色会独立于文本选区框的颜色进行设置。

| 类型               |
| ------------------ |
| [color](colors.md) |

---

### `disableFullscreenUI` <div className="label android">Android</div>

当为 `false` 时，如果文本输入周围可用空间较小（例如手机横屏时），操作系统可能会选择让用户在全屏文本输入模式中编辑文本。当为 `true` 时，此功能被禁用，用户将始终直接在文本输入中编辑文本。默认值为 `false`。

| 类型 |
| ---- |
| bool |

---

### `editable`

如果为 `false`，则文本不可编辑。默认值为 `true`。

| 类型 |
| ---- |
| bool |

---

### `enablesReturnKeyAutomatically` <div className="label ios">iOS</div>

如果为 `true`，当没有文本时，键盘会禁用回车键；当有文本时，会自动启用。默认值为 `false`。

| 类型 |
| ---- |
| bool |

---

### `enterKeyHint`

决定回车键上应显示的文本。其优先级高于 `returnKeyType` 属性。

以下值可跨平台使用：

- `done`
- `next`
- `search`
- `send`
- `go`

_仅 Android_

以下值仅适用于 Android：

- `previous`

_仅 iOS_

以下值仅适用于 iOS：

- `enter`

| 类型                                                              |
| ----------------------------------------------------------------- |
| enum('enter', 'done', 'next', 'previous', 'search', 'send', 'go') |

---

### `importantForAutofill` <div className="label android">Android</div>

告诉操作系统，在 Android API 26 及以上版本中，应用里的单个字段是否应包含在用于自动填充的视图结构中。可用值为 `auto`、`no`、`noExcludeDescendants`、`yes` 和 `yesExcludeDescendants`。默认值为 `auto`。

- `auto`：让 Android 系统使用其启发式方法判断该视图是否对自动填充重要。
- `no`：此视图对自动填充不重要。
- `noExcludeDescendants`：此视图及其子项对自动填充不重要。
- `yes`：此视图对自动填充重要。
- `yesExcludeDescendants`：此视图对自动填充重要，但其子项不重要。

| 类型                                                                       |
| -------------------------------------------------------------------------- |
| enum('auto', 'no', 'noExcludeDescendants', 'yes', 'yesExcludeDescendants') |

---

### `inlineImageLeft` <div className="label android">Android</div>

如果定义了该属性，将在左侧渲染所提供的图片资源。图片资源必须位于 `/android/app/src/main/res/drawable` 中，并按如下方式引用：

```
<TextInput
 inlineImageLeft='search_icon'
/>
```

| 类型   |
| ------ |
| string |

---

### `inlineImagePadding` <div className="label android">Android</div>

内联图片（如有）与文本输入本身之间的内边距。

| 类型   |
| ------ |
| number |

---

### `inputAccessoryViewID` <div className="label ios">iOS</div>

一个可选标识符，用于将自定义的 [InputAccessoryView](inputaccessoryview.md) 关联到此文本输入。该 InputAccessoryView 会在该文本输入获得焦点时显示在键盘上方。

| 类型   |
| ------ |
| string |

---

### `inputAccessoryViewButtonLabel` <div className="label ios">iOS</div>

一个可选标签，用于覆盖默认的 [InputAccessoryView](inputaccessoryview.md) 按钮标签。

默认情况下，默认按钮标签未本地化。请使用此属性提供本地化版本。

| 类型   |
| ------ |
| string |

---

### `inputMode`

作用类似于 HTML 中的 `inputmode` 属性，它决定打开哪种键盘，例如 `numeric`，且其优先级高于 `keyboardType`。

支持以下值：

- `none`
- `text`
- `decimal`
- `numeric`
- `tel`
- `search`
- `email`
- `url`

| 类型                                                                        |
| --------------------------------------------------------------------------- |
| enum('decimal', 'email', 'none', 'numeric', 'search', 'tel', 'text', 'url') |

---

### `keyboardAppearance` <div className="label ios">iOS</div>

决定键盘的颜色。

| 类型                             |
| -------------------------------- |
| enum('default', 'light', 'dark') |

---

### `keyboardType`

决定打开哪种键盘，例如 `numeric`。

查看所有类型的截图 [这里](https://davidl.fr/blog/keyboard-react-native-ios-android#all-react-native-keyboard-type-examples-i-os-on-the-left-android-on-the-right)。

以下值可跨平台使用：

- `default`
- `number-pad`
- `decimal-pad`
- `numeric`
- `email-address`
- `phone-pad`
- `url`

_仅 iOS_

以下值仅适用于 iOS：

- `ascii-capable`
- `ascii-capable-number-pad`
- `numbers-and-punctuation`
- `name-phone-pad`
- `twitter`
- `web-search`

_仅 Android_

以下值仅适用于 Android：

- `visible-password`

| 类型                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enum('default', 'email-address', 'numeric', 'phone-pad', 'ascii-capable', 'ascii-capable-number-pad', 'numbers-and-punctuation', 'url', 'number-pad', 'name-phone-pad', 'decimal-pad', 'twitter', 'web-search', 'visible-password') |

#### 示例

```SnackPlayer name=TextInput%20keyboardType&supportedPlatforms=ios,android&ext=tsx
import {useRef, useState, type ComponentRef} from 'react';
import {
  Pressable,
  StyleSheet,
  Text,
  TextInput,
  View,
  useColorScheme,
  type TextInputProps,
} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

type KeyboardType = NonNullable<TextInputProps['keyboardType']>;

const KEYBOARD_TYPES: {value: KeyboardType; platform?: 'iOS' | 'Android'}[] = [
  {value: 'default'},
  {value: 'number-pad'},
  {value: 'decimal-pad'},
  {value: 'numeric'},
  {value: 'email-address'},
  {value: 'phone-pad'},
  {value: 'url'},
  {value: 'ascii-capable', platform: 'iOS'},
  {value: 'ascii-capable-number-pad', platform: 'iOS'},
  {value: 'numbers-and-punctuation', platform: 'iOS'},
  {value: 'name-phone-pad', platform: 'iOS'},
  {value: 'twitter', platform: 'iOS'},
  {value: 'web-search', platform: 'iOS'},
  {value: 'visible-password', platform: 'Android'},
];

const App = () => {
  const [keyboardType, setKeyboardType] = useState<KeyboardType>('default');
  const inputRef = useRef<ComponentRef<typeof TextInput>>(null);
  const isDark = useColorScheme() === 'dark';
  const textColor = isDark ? 'white' : 'black';

  const select = (value: KeyboardType) => {
    setKeyboardType(value);
    // Keep the keyboard open while switching between values.
    inputRef.current?.focus();
  };

  return (
    <SafeAreaProvider>
      <SafeAreaView
        style={[
          styles.container,
          {backgroundColor: isDark ? 'black' : 'white'},
        ]}>
        <Text style={[styles.current, {color: textColor}]}>
          keyboardType="{keyboardType}"
        </Text>
        <TextInput
          ref={inputRef}
          style={[styles.input, {color: textColor}]}
          placeholder="Tap here to open the keyboard"
          placeholderTextColor="gray"
          autoCapitalize="none"
          autoCorrect={false}
          keyboardType={keyboardType}
        />
        <View style={styles.row}>
          {KEYBOARD_TYPES.map(({value, platform}) => (
            <Pressable
              key={value}
              onPress={() => select(value)}
              style={[
                styles.button,
                keyboardType === value && styles.selected,
              ]}>
              <Text
                style={
                  keyboardType === value
                    ? styles.selectedText
                    : {color: textColor}
                }>
                {value}
                {platform ? ` (${platform})` : ''}
              </Text>
            </Pressable>
          ))}
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 12,
  },
  row: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 8,
    marginVertical: 8,
  },
  button: {
    borderWidth: 1,
    borderColor: 'gray',
    borderRadius: 8,
    paddingVertical: 6,
    paddingHorizontal: 10,
  },
  selected: {
    backgroundColor: 'dodgerblue',
    borderColor: 'dodgerblue',
  },
  selectedText: {
    color: 'white',
  },
  current: {
    fontSize: 16,
    fontWeight: 'bold',
    marginVertical: 8,
  },
  input: {
    height: 40,
    borderWidth: 1,
    borderColor: 'gray',
    padding: 10,
  },
});

export default App;
```

---

### `lineBreakStrategyIOS` <div className="label ios">iOS</div>

在 iOS 14+ 上设置换行策略。可能的值为 `none`、`standard`、`hangul-word` 和 `push-out`。

| 类型                                                        | 默认值   |
| ----------------------------------------------------------- | -------- |
| enum(`'none'`, `'standard'`, `'hangul-word'`, `'push-out'`) | `'none'` |

---

### `lineBreakModeIOS` <div className="label ios">iOS</div>

设置 iOS 上的换行模式。可能的值为 `wordWrapping`、`char`、`clip`、`head`、`middle` 和 `tail`。

| 类型                                                                       | 默认值           |
| -------------------------------------------------------------------------- | ---------------- |
| enum(`'wordWrapping'`, `'char'`, `'clip'`, `'head'`, `'middle'`, `'tail'`) | `'wordWrapping'` |

---

### `maxFontSizeMultiplier`

指定在启用 `allowFontScaling` 时字体可达到的最大缩放比例。可能值：

- `null/undefined`（默认）：继承自父节点或全局默认值（0）
- `0`：无限制，忽略父级/全局默认值
- `>= 1`：将此节点的 `maxFontSizeMultiplier` 设置为该值

| 类型   |
| ------ |
| number |

---

### `maxLength`

限制可输入的最大字符数。请使用此属性，而不是在 JS 中实现逻辑，以避免闪烁。

| 类型   |
| ------ |
| number |

---

### `multiline`

如果为 `true`，文本输入可支持多行。默认值为 `false`。

:::note
需要注意的是，这会在 iOS 上将文本对齐到顶部，而在 Android 上则居中。若要在两个平台上获得相同的行为，请将 `textAlignVertical` 设置为 `top`。
:::

| 类型 |
| ---- |
| bool |

---

### `numberOfLines`

:::note
iOS 上的 `numberOfLines` 仅在 [新架构](/architecture/landing-page) 中可用
:::

设置 `TextInput` 的最大行数。将其与 `multiline` 设为 `true` 一起使用，以便可以填满这些行。

| 类型   |
| ------ |
| number |

---

### `onBlur`

文本输入失去焦点时调用的回调。

:::note
如果你尝试从 `nativeEvent` 中访问 `text` 值，请记住最终得到的值可能是 `undefined`，这可能导致意外错误。如果你想获取 TextInput 的最后一个值，可以使用 [`onEndEditing`](textinput#onendediting) 事件，它会在编辑完成时触发。
:::

| 类型                                                     |
| -------------------------------------------------------- |
| `md ({nativeEvent: [TargetEvent](targetevent)}) => void` |

---

### `onChange`

文本输入的文本发生变化时调用的回调。

| 类型                                                  |
| ----------------------------------------------------- |
| (`{nativeEvent: {eventCount, target, text}}`) => void |

---

### `onChangeText`

文本输入的文本发生变化时调用的回调。变更后的文本会作为单个字符串参数传递给回调处理函数。

| 类型     |
| -------- |
| function |

---

### `onContentSizeChange`

文本输入内容尺寸发生变化时调用的回调。

仅适用于多行文本输入。

| 类型                                                       |
| ---------------------------------------------------------- |
| (`{nativeEvent: {contentSize: {width, height} }}`) => void |

---

### `onEndEditing`

文本输入结束时调用的回调。

| 类型     |
| -------- |
| function |

---

### `onPress`

检测到单击手势时调用。

| 类型 |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

---

### `onPressIn`

触摸开始时调用的回调。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

---

### `onPressOut`

触摸释放时调用的回调。

| 类型                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

---

### `onFocus`

文本输入获得焦点时调用的回调。

| 类型                                                     |
| -------------------------------------------------------- |
| `md ({nativeEvent: [TargetEvent](targetevent)}) => void` |

---

### `onInsertInputSuggestion` <div className="label ios">iOS</div>

当用户轻点需要应用处理的键盘建议时调用的回调函数。需要 iOS 18.4 或更高版本。

`nativeEvent.kind` 表示建议的类型：

- `'smartReply'`：针对 `kind: 'mail'` 类型的 [`conversationContext`](#conversationcontext-ios) 提供的智能回复。`nativeEvent.smartReply` 包含智能回复的文本。键盘不会将其输入到输入框中，因此如果未设置此属性，用户轻点邮件的智能回复时不会有任何反应。对于 `kind: 'message'`，智能回复会直接输入到输入框中，不会调用此回调。
- `'photoSearch'`（iOS 27 及更高版本）：键盘检测到查找照片的请求，例如会话中的最后一条消息索要照片。`whoValues`、`whatValues`、`whereValues` 和 `whenValues` 分别包含要搜索的人物、主题、地点和时间。对于“photos from Paris last summer”，`whereValues` 为 `['Paris']`，`whenValues` 为 `['last summer']`。
- `'base'`：其他类型的建议。

```tsx
<TextInput
  conversationContext={mailContext}
  onInsertInputSuggestion={({nativeEvent}) => {
    if (nativeEvent.kind === 'smartReply') {
      setDraft(nativeEvent.smartReply);
    }
  }}
/>
```

| 类型 |
| ---------------------------------------------------------------------------------------------- |
| (`{nativeEvent: {kind, smartReply, whoValues, whatValues, whereValues, whenValues} }`) => void |

---

### `onKeyPress`

按下按键时调用的回调。该回调会接收一个对象，其中 `keyValue` 对于相应按键会是 `'Enter'` 或 `'Backspace'`，否则为输入的字符，包括空格对应的 `' '`。它会在 `onChange` 回调之前触发。注意：在 Android 上，仅处理软键盘输入，不处理硬件键盘输入。

| 类型                                        |
| ------------------------------------------- |
| (`{nativeEvent: {key: keyValue} }`) => void |

---

### `onLayout`

在挂载和布局变化时调用。

| 类型                                                     |
| -------------------------------------------------------- |
| `md ({nativeEvent: [LayoutEvent](layoutevent)}) => void` |

---

### `onScroll`

内容滚动时调用。在 Android 上，`contentSize` 不会出于性能原因提供，但可能还包含 `ScrollEvent` 的其他属性。

| 类型                                                |
| --------------------------------------------------- |
| (`{nativeEvent: {contentOffset: {x, y} }}`) => void |

---

### `onSelectionChange`

文本输入选择变化时调用的回调。

| 类型                                                  |
| ----------------------------------------------------- |
| (`{nativeEvent: {selection: {start, end} }}`) => void |

---

### `onSubmitEditing`

文本输入的提交按钮被按下时调用的回调。

| 类型                                                  |
| ----------------------------------------------------- |
| (`{nativeEvent: {text, eventCount, target}}`) => void |

请注意，在 iOS 上，当使用 `keyboardType="phone-pad"` 时不会调用此方法。

---

### `placeholder`

在输入文本之前将要渲染的字符串。

| 类型   |
| ------ |
| string |

---

### `placeholderTextColor`

占位符字符串的文本颜色。

| 类型               |
| ------------------ |
| [color](colors.md) |

---

### `readOnly`

如果为 `true`，则文本不可编辑。默认值为 `false`。

| 类型 |
| ---- |
| bool |

---

### `returnKeyLabel` <div className="label android">Android</div>

将回车键设置为该标签。请将其替代 `returnKeyType` 使用。

| 类型   |
| ------ |
| string |

---

### `returnKeyType`

决定回车键应如何显示。在 Android 上，你也可以使用 `returnKeyLabel`。

_跨平台_

以下值可跨平台使用：

- `done`
- `go`
- `next`
- `search`
- `send`

_仅 Android_

以下值仅适用于 Android：

- `none`
- `previous`

_仅 iOS_

以下值仅适用于 iOS：

- `default`
- `emergency-call`
- `google`
- `join`
- `route`
- `yahoo`

| 类型                                                                                                                              |
| --------------------------------------------------------------------------------------------------------------------------------- |
| enum('done', 'go', 'next', 'search', 'send', 'none', 'previous', 'default', 'emergency-call', 'google', 'join', 'route', 'yahoo') |

#### 示例

```SnackPlayer name=TextInput%20returnKeyType&supportedPlatforms=ios,android&ext=tsx
import {useRef, useState, type ComponentRef} from 'react';
import {
  Pressable,
  StyleSheet,
  Text,
  TextInput,
  View,
  useColorScheme,
  type TextInputProps,
} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

type ReturnKeyType = NonNullable<TextInputProps['returnKeyType']>;

const RETURN_KEY_TYPES: {
  value: ReturnKeyType;
  platform?: 'iOS' | 'Android';
}[] = [
  {value: 'done'},
  {value: 'go'},
  {value: 'next'},
  {value: 'search'},
  {value: 'send'},
  {value: 'none', platform: 'Android'},
  {value: 'previous', platform: 'Android'},
  {value: 'default', platform: 'iOS'},
  {value: 'emergency-call', platform: 'iOS'},
  {value: 'google', platform: 'iOS'},
  {value: 'join', platform: 'iOS'},
  {value: 'route', platform: 'iOS'},
  {value: 'yahoo', platform: 'iOS'},
];

const App = () => {
  const [returnKeyType, setReturnKeyType] = useState<ReturnKeyType>('done');
  const inputRef = useRef<ComponentRef<typeof TextInput>>(null);
  const isDark = useColorScheme() === 'dark';
  const textColor = isDark ? 'white' : 'black';

  const select = (value: ReturnKeyType) => {
    setReturnKeyType(value);
    // Keep the keyboard open while switching between values.
    inputRef.current?.focus();
  };

  return (
    <SafeAreaProvider>
      <SafeAreaView
        style={[
          styles.container,
          {backgroundColor: isDark ? 'black' : 'white'},
        ]}>
        <Text style={[styles.current, {color: textColor}]}>
          returnKeyType="{returnKeyType}"
        </Text>
        <TextInput
          ref={inputRef}
          style={[styles.input, {color: textColor}]}
          placeholder="Tap here to open the keyboard"
          placeholderTextColor="gray"
          autoCapitalize="none"
          autoCorrect={false}
          returnKeyType={returnKeyType}
        />
        <View style={styles.row}>
          {RETURN_KEY_TYPES.map(({value, platform}) => (
            <Pressable
              key={value}
              onPress={() => select(value)}
              style={[
                styles.button,
                returnKeyType === value && styles.selected,
              ]}>
              <Text
                style={
                  returnKeyType === value
                    ? styles.selectedText
                    : {color: textColor}
                }>
                {value}
                {platform ? ` (${platform})` : ''}
              </Text>
            </Pressable>
          ))}
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 12,
  },
  row: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 8,
    marginVertical: 8,
  },
  button: {
    borderWidth: 1,
    borderColor: 'gray',
    borderRadius: 8,
    paddingVertical: 6,
    paddingHorizontal: 10,
  },
  selected: {
    backgroundColor: 'dodgerblue',
    borderColor: 'dodgerblue',
  },
  selectedText: {
    color: 'white',
  },
  current: {
    fontSize: 16,
    fontWeight: 'bold',
    marginVertical: 8,
  },
  input: {
    height: 40,
    borderWidth: 1,
    borderColor: 'gray',
    padding: 10,
  },
});

export default App;
```

### `rejectResponderTermination` <div className="label ios">iOS</div>

如果为 `true`，允许 TextInput 将触摸事件传递给父组件。这使得诸如 SwipeableListView 之类的组件在 iOS 上也可以像 Android 默认那样从 TextInput 开始滑动。如果为 `false`，TextInput 总是会请求处理输入（除非被禁用）。默认值为 `true`。

| 类型 |
| ---- |
| bool |

---

### `rows` <div className="label android">Android</div>

设置 `TextInput` 的行数。将其与 `multiline` 设为 `true` 一起使用，以便可以填满这些行。

| 类型   |
| ------ |
| number |

---

### `scrollEnabled` <div className="label ios">iOS</div>

如果为 `false`，则会禁用文本视图滚动。默认值为 `true`。仅适用于 `multiline={true}`。

| 类型 |
| ---- |
| bool |

---

### `secureTextEntry`

如果为 `true`，文本输入会隐藏输入的文本，以保护密码等敏感文本的安全。默认值为 `false`。不适用于 `multiline={true}`。

| 类型 |
| ---- |
| bool |

---

### `selection`

文本输入选区的起始和结束位置。将起始和结束设置为相同值即可定位光标。

| 类型                                  |
| ------------------------------------- |
| object: `{start: number,end: number}` |

---

### `selectionColor`

文本输入的高亮、选区拖拽手柄以及光标颜色。

| 类型               |
| ------------------ |
| [color](colors.md) |

---

### `selectionHandleColor` <div className="label android">Android</div>

设置选区拖拽手柄的颜色。与 `selectionColor` 不同，它允许独立自定义选区手柄颜色，而不受选区颜色影响。

| 类型               |
| ------------------ |
| [color](colors.md) |

---

### `selectTextOnFocus`

如果为 `true`，获得焦点时会自动选中全部文本。

| 类型 |
| ---- |
| bool |

---

### `showSoftInputOnFocus`

当为 `false` 时，会阻止字段获得焦点时显示软键盘。默认值为 `true`。

| 类型 |
| ---- |
| bool |

---

### `smartInsertDelete` <div className="label ios">iOS</div>

如果为 `false`，iOS 系统在粘贴后不会额外插入空格，也不会在剪切或删除操作后删除一个或两个空格。

| 类型 | 默认值 |
| ---- | ------ |
| bool | `true` |

---

### `spellCheck` <div className="label ios">iOS</div>

如果为 `false`，则禁用拼写检查样式（即红色下划线）。默认值继承自 `autoCorrect`。

| 类型 |
| ---- |
| bool |

---

### `submitBehavior`

当按下回车键时，

对于单行输入：

- `'newline'` 默认映射为 `'blurAndSubmit'`
- `undefined` 默认映射为 `'blurAndSubmit'`

对于多行输入：

- `'newline'` 会添加一个换行符
- `undefined` 默认映射为 `'newline'`

对于单行和多行输入都适用：

- `'submit'` 只会发送提交事件，不会使输入框失去焦点
- `'blurAndSubmit`' 会同时使输入框失去焦点并发送提交事件

| 类型                                       |
| ------------------------------------------ |
| enum('submit', 'blurAndSubmit', 'newline') |

---

### `textAlign`

设置输入文本的对齐方式。`start` 和 `end` 会根据布局方向将文本对齐到起始边缘或结束边缘。与 `left` 和 `right` 不同，它们可以适应从右到左的布局。

`textAlign` 的可能值为：

- `left`
- `center`
- `right`
- `start`
- `end`

| 类型                            |
| ----------------------------------------------- |
| enum('left', 'center', 'right', 'start', 'end') |

---

### `textAlignVertical` <div className="label android">Android</div>

将输入文本对齐到输入框的顶部、中间或底部。默认值为 `auto`。

`textAlignVertical` 的可选值为：

- `auto`
- `top`
- `bottom`
- `center`

| 类型 |
| --------------------------------------- |
| enum('auto', 'top', 'bottom', 'center') |

---

### `textContentType` <div className="label ios">iOS</div>

向键盘和系统提供有关用户输入内容预期语义含义的信息。

:::note
[`autoComplete`](#autocomplete) 提供相同功能，并可在所有平台上使用。你可以使用 [`Platform.select`](/docs/next/platform#select) 来实现不同的平台行为。

避免同时使用 `textContentType` 和 `autoComplete`。为保证向后兼容，当两者都设置时，`textContentType` 具有优先级。
:::

你可以将 `textContentType` 设置为 `username` 或 `password`，以启用从设备钥匙串自动填充登录信息。

`newPassword` 可用于指示用户可能希望保存到钥匙串中的新密码输入，而 `oneTimeCode` 可用于指示某个字段可以通过短信中收到的验证码自动填充。

要禁用自动填充，请将 `textContentType` 设置为 `none`。

`textContentType` 的可能值为：

- `none`
- `addressCity`
- `addressCityAndState`
- `addressState`
- `birthdate`（iOS 17+）
- `birthdateDay`（iOS 17+）
- `birthdateMonth`（iOS 17+）
- `birthdateYear`（iOS 17+）
- `cellularEID`（iOS 17.4+）
- `cellularIMEI`（iOS 17.4+）
- `countryName`
- `creditCardExpiration`（iOS 17+）
- `creditCardExpirationMonth`（iOS 17+）
- `creditCardExpirationYear`（iOS 17+）
- `creditCardFamilyName`（iOS 17+）
- `creditCardGivenName`（iOS 17+）
- `creditCardMiddleName`（iOS 17+）
- `creditCardName`（iOS 17+）
- `creditCardNumber`
- `creditCardSecurityCode`（iOS 17+）
- `creditCardType`（iOS 17+）
- `dateTime`
- `emailAddress`
- `familyName`
- `flightNumber`
- `fullStreetAddress`
- `givenName`
- `jobTitle`
- `location`
- `middleName`
- `name`
- `namePrefix`
- `nameSuffix`
- `newPassword`
- `nickname`
- `oneTimeCode`
- `organizationName`
- `password`
- `postalCode`
- `shipmentTrackingNumber`
- `streetAddressLine1`
- `streetAddressLine2`
- `sublocality`
- `telephoneNumber`
- `URL`
- `username`

| 类型                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enum('none', 'addressCity', 'addressCityAndState', 'addressState', 'birthdate', 'birthdateDay', 'birthdateMonth', 'birthdateYear', 'cellularEID', 'cellularIMEI', 'countryName', 'creditCardExpiration', 'creditCardExpirationMonth', 'creditCardExpirationYear', 'creditCardFamilyName', 'creditCardGivenName', 'creditCardMiddleName', 'creditCardName', 'creditCardNumber', 'creditCardSecurityCode', 'creditCardType', 'dateTime', 'emailAddress', 'familyName', 'flightNumber', 'fullStreetAddress', 'givenName', 'jobTitle', 'location', 'middleName', 'name', 'namePrefix', 'nameSuffix', 'newPassword', 'nickname', 'oneTimeCode', 'organizationName', 'password', 'postalCode', 'shipmentTrackingNumber', 'streetAddressLine1', 'streetAddressLine2', 'sublocality', 'telephoneNumber', 'URL', 'username') |

---

### `passwordRules` <div className="label ios">iOS</div>

在 iOS 上将 `textContentType` 设为 `newPassword` 时，我们可以让操作系统了解密码的最低要求，以便它生成满足这些要求的密码。要创建有效的 `PasswordRules` 字符串，请参阅 [Apple 文档](https://developer.apple.com/password-rules/)。

:::tip
如果密码生成对话框没有出现，请确保：

- 已启用自动填充：**设置** → **密码与账户** → 将 **自动填充密码** 开关设为“开”；
- 使用了 iCloud 钥匙串：**设置** → **Apple ID** → **iCloud** → **钥匙串** → 将 **iCloud 钥匙串** 开关设为“开”。
  :::

| 类型   |
| ------ |
| string |

---

### `style`

请注意，并非所有 Text 样式都受支持，未受支持内容的不完整列表包括：

- `borderLeftWidth`
- `borderTopWidth`
- `borderRightWidth`
- `borderBottomWidth`
- `borderTopLeftRadius`
- `borderTopRightRadius`
- `borderBottomRightRadius`
- `borderBottomLeftRadius`

[样式](style.md)

| 类型                  |
| --------------------- |
| [Text](text.md#style) |

---

### `textBreakStrategy` <div className="label android">Android</div>

在 Android API 23+ 上设置文本换行策略，可用值为 `simple`、`highQuality`、`balanced`。默认值为 `highQuality`。

| 类型                                      |
| ----------------------------------------- |
| enum('simple', 'highQuality', 'balanced') |

---

### `underlineColorAndroid` <div className="label android">Android</div>

`TextInput` 下划线的颜色。

| 类型               |
| ------------------ |
| [color](colors.md) |

---

### `value`

要显示在文本输入中的值。`TextInput` 是一个受控组件，这意味着如果提供了该属性，原生值将被强制与此 `value` 属性保持一致。对于大多数使用场景，这都很好用，但在某些情况下可能会导致闪烁——一种常见原因是通过保持 `value` 不变来阻止编辑。除了设置相同的值之外，也可以设置 `editable={false}`，或者设置/更新 `maxLength` 来在避免闪烁的同时阻止不必要的编辑。

| 类型   |
| ------ |
| string |

## 方法

### `.focus()`

```tsx
focus();
```

使原生输入请求焦点。

### `.blur()`

```tsx
blur();
```

使原生输入失去焦点。

### `clear()`

```tsx
clear();
```

清除 `TextInput` 中的所有文本。

---

### `isFocused()`

```tsx
isFocused(): boolean;
```

如果输入当前获得焦点则返回 `true`；否则返回 `false`。

# 已知问题

- [react-native#19096](https://github.com/react/react-native/issues/19096)：不支持 Android 的 `onKeyPreIme`。
- [react-native#19366](https://github.com/react/react-native/issues/19366)：通过返回键关闭 Android 键盘后调用 .focus()，无法再次弹出键盘。
- [react-native#26799](https://github.com/react/react-native/issues/26799)：当 `keyboardType="email-address"` 或 `keyboardType="phone-pad"` 时，Android 不支持 `secureTextEntry`。
