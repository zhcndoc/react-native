---
id: modal
title: 模态框
---

Modal 组件是一种在包裹视图之上展示内容的基本方式。

## 示例

```SnackPlayer name=Modal&supportedPlatforms=android,ios
import {useState} from 'react';
import {Alert, Modal, StyleSheet, Text, Pressable, View} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const [modalVisible, setModalVisible] = useState(false);
  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.centeredView}>
        <Modal
          animationType="slide"
          transparent={true}
          visible={modalVisible}
          onRequestClose={() => {
            Alert.alert('模态框已关闭。');
            setModalVisible(!modalVisible);
          }}>
          <View style={styles.centeredView}>
            <View style={styles.modalView}>
              <Text style={styles.modalText}>你好，世界！</Text>
              <Pressable
                style={[styles.button, styles.buttonClose]}
                onPress={() => setModalVisible(!modalVisible)}>
                <Text style={styles.textStyle}>隐藏模态框</Text>
              </Pressable>
            </View>
          </View>
        </Modal>
        <Pressable
          style={[styles.button, styles.buttonOpen]}
          onPress={() => setModalVisible(true)}>
          <Text style={styles.textStyle}>显示模态框</Text>
        </Pressable>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  centeredView: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  modalView: {
    margin: 20,
    backgroundColor: 'white',
    borderRadius: 20,
    padding: 35,
    alignItems: 'center',
    shadowColor: '#000',
    shadowOffset: {
      width: 0,
      height: 2,
    },
    shadowOpacity: 0.25,
    shadowRadius: 4,
    elevation: 5,
  },
  button: {
    borderRadius: 20,
    padding: 10,
    elevation: 2,
  },
  buttonOpen: {
    backgroundColor: '#F194FF',
  },
  buttonClose: {
    backgroundColor: '#2196F3',
  },
  textStyle: {
    color: 'white',
    fontWeight: 'bold',
    textAlign: 'center',
  },
  modalText: {
    marginBottom: 15,
    textAlign: 'center',
  },
});

export default App;
```

---

# 参考

## 属性

### [View 属性](view.md#props)

继承 [View 属性](view.md#props)。

---

### `animationType`

`animationType` 属性控制 modal 的动画方式。

可选值：

- `slide` 从底部滑入
- `fade` 淡入视图
- `none` 不带动画显示

| 类型                                | 默认值 |
| ----------------------------------- | ------ |
| enum(`'none'`, `'slide'`, `'fade'`) | `none` |

---

### `backdropColor`

modal 的 `backdropColor`（或 modal 容器的背景色）。如果未提供且 `transparent` 为 `false`，默认为 `white`。当 `transparent` 为 `true` 时忽略此项。

| 类型           | 默认值 |
| -------------- | ------ |
| [颜色](colors) | white  |

---

### `hardwareAccelerated` <div className="label android">Android</div>

`hardwareAccelerated` 属性控制是否为底层窗口强制启用硬件加速。

| 类型 | 默认值  |
| ---- | ------- |
| bool | `false` |

---

### `navigationBarTranslucent` <div className="label android">Android</div>

`navigationBarTranslucent` 属性决定你的 modal 是否应显示在系统导航栏之下。不过，还需要将 `statusBarTranslucent` 设为 `true`，才能使导航栏透明。

| 类型 | 默认值  |
| ---- | ------- |
| bool | `false` |

---

### `onDismiss` <div className="label ios">iOS</div>

`onDismiss` 属性允许传入一个函数，该函数会在 modal 被关闭后调用一次。

| 类型     |
| -------- |
| function |

---

### `onOrientationChange` <div className="label ios">iOS</div>

当 modal 显示期间方向发生变化时，会调用 `onOrientationChange` 回调。提供的方向只会是 `'portrait'` 或 `'landscape'`。无论当前方向如何，在初始渲染时也会调用此回调。

| 类型     |
| -------- |
| function |

---

### `allowSwipeDismissal` <div className="label ios">iOS</div>

控制是否可以在 iOS 上通过向下滑动来关闭 modal。
这要求你实现 `onRequestClose` 属性来处理关闭逻辑。

| 类型 | 默认值  |
| ---- | ------- |
| bool | `false` |

---

### `ref`

挂载时会被赋值为一个 [元素节点](element-nodes) 的 ref setter。

---

### `onRequestClose`

当用户在 Android 上点击硬件返回按钮，或在 Apple TV 上点击菜单按钮时，会调用 `onRequestClose` 回调。由于这是必需属性，请注意，只要 modal 处于打开状态，`BackHandler` 事件就不会被触发。
在 iOS 上，当使用 `presentationStyle` 为 `pageSheet` 或 `formSheet` 时，通过拖拽手势关闭 Modal 会调用此回调。启用 `allowSwipeDismissal` 后，此回调会在关闭 modal 之后调用。

| 类型                                                                                                                                                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| function <div className="label basic required">必需</div><div className="label android">Android</div><div className="label tv">电视</div><hr />function <div className="label ios">iOS</div> |

---

### `onShow`

`onShow` 属性允许传入一个函数，该函数会在 modal 显示后调用一次。

| 类型     |
| -------- |
| function |

---

### `presentationStyle` <div className="label ios">iOS</div>

`presentationStyle` 属性控制模态框的呈现方式（通常用于 iPad 或大屏 iPhone 等较大的设备）。详情请参阅 https://developer.apple.com/reference/uikit/uimodalpresentationstyle 。在 iOS 上，当 [`transparent`](#transparent) 为 `true` 时，此属性会被忽略。

可选值：

- `fullScreen` 完全覆盖屏幕
- `pageSheet` 居中覆盖纵向宽度的视图（仅适用于较大设备）
- `formSheet` 居中覆盖较窄宽度的视图（仅适用于较大设备）
- `overFullScreen` 完全覆盖屏幕，但允许透明

| 类型                                                                   | 默认值                                                                                    |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| enum(`'fullScreen'`, `'pageSheet'`, `'formSheet'`, `'overFullScreen'`) | `fullScreen` 当 `transparent={false}` 时<hr />`overFullScreen` 当 `transparent={true}` 时 |

#### 示例

```SnackPlayer name=Modal%20presentationStyle&supportedPlatforms=ios&ext=tsx
import {useState} from 'react';
import {
  Modal,
  Pressable,
  StyleSheet,
  Text,
  View,
  useColorScheme,
} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const STYLES = [
  'fullScreen',
  'pageSheet',
  'formSheet',
  'overFullScreen',
] as const;

const App = () => {
  const [modalVisible, setModalVisible] = useState(false);
  const [style, setStyle] = useState<(typeof STYLES)[number]>('pageSheet');
  const isDark = useColorScheme() === 'dark';
  const theme = {
    background: {backgroundColor: isDark ? 'black' : 'white'},
    text: {color: isDark ? 'white' : 'black'},
  };

  return (
    <SafeAreaProvider>
      <SafeAreaView style={[styles.container, theme.background]}>
        <Text style={[styles.title, theme.text]}>presentationStyle</Text>
        <View style={styles.options}>
          {STYLES.map(option => (
            <Pressable
              key={option}
              style={[styles.chip, style === option && styles.chipSelected]}
              onPress={() => setStyle(option)}>
              <Text
                style={[
                  styles.chipText,
                  style === option && styles.chipTextSelected,
                ]}>
                {option}
              </Text>
            </Pressable>
          ))}
        </View>
        <Text style={[styles.current, theme.text]}>Current: {style}</Text>
        <Pressable
          style={[styles.button, styles.buttonOpen]}
          onPress={() => setModalVisible(true)}>
          <Text style={styles.buttonText}>Open modal</Text>
        </Pressable>
        <Modal
          animationType="slide"
          presentationStyle={style}
          visible={modalVisible}
          onRequestClose={() => setModalVisible(false)}>
          <View style={[styles.modalContent, theme.background]}>
            <Text style={[styles.title, theme.text]}>{style}</Text>
            <Text style={[styles.modalText, theme.text]}>
              This modal uses presentationStyle="{style}".
            </Text>
            <Pressable
              style={[styles.button, styles.buttonClose]}
              onPress={() => setModalVisible(false)}>
              <Text style={styles.buttonText}>Close</Text>
            </Pressable>
          </View>
        </Modal>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 16,
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  options: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'center',
  },
  chip: {
    borderWidth: 1,
    borderColor: '#2196F3',
    borderRadius: 16,
    paddingVertical: 6,
    paddingHorizontal: 12,
    margin: 4,
  },
  chipSelected: {
    backgroundColor: '#2196F3',
  },
  chipText: {
    color: '#2196F3',
  },
  chipTextSelected: {
    color: 'white',
    fontWeight: 'bold',
  },
  current: {
    marginVertical: 16,
  },
  button: {
    borderRadius: 20,
    padding: 10,
  },
  buttonOpen: {
    backgroundColor: '#F194FF',
  },
  buttonClose: {
    backgroundColor: '#2196F3',
  },
  buttonText: {
    color: 'white',
    fontWeight: 'bold',
    textAlign: 'center',
  },
  modalContent: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 16,
  },
  modalText: {
    marginBottom: 15,
    textAlign: 'center',
  },
});

export default App;
```

---

### `statusBarTranslucent` <div className="label android">Android</div>

`statusBarTranslucent` 属性决定你的 modal 是否应显示在系统状态栏之下。

| 类型 | 默认值  |
| ---- | ------- |
| bool | `false` |

---

### `supportedOrientations` <div className="label ios">iOS</div>

`supportedOrientations` 属性允许 modal 旋转到所指定的任一方向。在 iOS 上，modal 仍然会受到应用 Info.plist 中 `UISupportedInterfaceOrientations` 字段的限制。

:::note
当 `presentationStyle` 为 `pageSheet` 或 `formSheet` 时，此属性在 iOS 上会被忽略。
:::

| 类型                                                                                                           | 默认值         |
| -------------------------------------------------------------------------------------------------------------- | -------------- |
| array of enums(`'portrait'`, `'portrait-upside-down'`, `'landscape'`, `'landscape-left'`, `'landscape-right'`) | `['portrait']` |

---

### `transparent`

`transparent` 属性决定模态框是否填满整个视图。设为 `true` 时，模态框会在透明背景上渲染。在 iOS 上，`transparent={true}` 还会让模态框以 `overFullScreen` 方式呈现，因此 `presentationStyle` 属性会被忽略。

| 类型 | 默认值  |
| ---- | ------- |
| bool | `false` |

---

### `visible`

`visible` 属性决定你的 modal 是否可见。

| 类型 | 默认值 |
| ---- | ------ |
| bool | `true` |
