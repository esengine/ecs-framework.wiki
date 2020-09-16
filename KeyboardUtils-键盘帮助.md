# KeyboardUtils

用于键盘状态检测。框架内请使用Input类（封装了鼠标和键盘事件）。以下文档均为Input类

### isKeyPressed(key: Keys): boolean

只有在当前帧按下并且在上一帧没有按下时才算press 示例

```typescript
// 检测z键是否按下
let isPressed = Input.isKeyPressed(Keys.z);
```

#### isKeyPressedBoth(keyA: Keys, keyB: Keys): boolean

检测两个键是否有一个按下，只要有一个按下则为true

```typescript
let isPressed = Input.isKeyPressedBoth(Keys.z, Keys.a);
```

#### isKeyDown(key: Keys): boolean

检测按键是否按下状态

```typescript
let isDown = Input.isKeyDown(Keys.z);
```

#### isKeyDownBoth(keyA: Keys, keyB: Keys): boolean

检测某一个按键是否按下，只有有一个按下则为true

```typescript
let isDown = Input.isKeyDownBoth(Keys.z, Keys.a);
```

#### isKeyReleasedBoth(key: Keys): boolean

检测按键是否释放

```typescript
let isReleased = Input.isKeyReleased(Keys.a);
```

#### isKeyReleasedBoth(keyA: Keys, keyB: Keys): boolean

检测某一个按键是否释放，只要有一个释放则为释放

```typescript
let isReleased = Input.isKeyReleasedBoth(Keys.z, Keys.a);
```



## 虚拟输入类

框架中引入了虚拟输入类，这里只介绍针对键盘的虚拟输入。虚拟输入用于解决多键冲突或多键操作时的便捷助手类。例如当你按下z或者按下a键都是攻击键或者向左和向右移动键一起按时抵消移动等操作，虚拟输入类则帮助很大。

### VirtualButton

用布尔值表示的虚拟输入。除了简单地检查当前按钮状态, 您还可以询问它是否刚刚被按下或释放了这个按钮。

您还可以将按下的按钮存储在缓冲区中一段有限的时间，或者直到调用`consumeBuffer()`将其使用为止

示例：（用于解决多按键对应一个功能）

```typescript
// 定义一个攻击按钮
let fireInput = new VirtualButton();
// 定义z键为攻击按钮
let zKey = fireInput.addKeyboardKey(Keys.z);
// 定义a键为攻击按钮
fireInput.addKeyboardKey(Keys.a);

// 还可以查看z键是否按下/释放
let isPressed = zKey.isPressed();
let isDown = zKey.isDown();
let isReleased = zKey.isReleased();
```

### VirtualIntegerAxis

用int(-1、0或1)表示的虚拟输入。它对应的输入可以从上到下或者从左到右

示例：（用于解决向左和向右移动键一起按时抵消移动等操作）

```typescript
let xAxisInput = new VirtualIntegerAxis();
// 如果向左向右同时按下则互相抵消
xAxisInput.addKeyboardKeys(OverlapBehavior.cancelOut, Keys.left, Keys.right);
// 如果向左向右同时按下取最后一个按下的
// xAxisInput.addKeyboardKeys(OverlapBehavior.takeNewer, Keys.left, Keys.right);
// 如果向左向右同时按下取最先按下的
// xAxisInput.addKeyboardKeys(OverlapBehavior.takeOlder, Keys.left, Keys.right);
```



