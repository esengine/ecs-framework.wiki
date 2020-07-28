每个场景中都应该有一个默认的场景，框架提供了 `es.Scene` 基类，一旦您添加了第一个场景后，场景中将始终保持有且仅有一个场景被激活。

每个场景切换时有特殊的 SceneTransition 类帮助过渡场景。引擎默认提供了一些简单方便的场景过渡

- FadeTransition 渐隐过渡
- WindTransition(不推荐 因为使用shader 小游戏中可能出现性能问题)

你也可以自己通过继承 SceneTransition来实现自己的过渡效果

### 第一个场景

新建一个场景类 继承 Scene

```ts
class MainScene extends es.Scene {

}
```

#### 生命周期

- onStart
当场景被设置为当前场景时调用
- onActive
场景由deactive变为active时调用（一般用于重新获得焦点）
- onDeactive
场景失去焦点时调用
- unload
场景被移除时 用于卸载资源
- update
每帧都触发

#### 场景过渡 SceneTransition
场景过渡用的十分频繁 为了方便使用 场景中提供了一些回调帮助您控制过渡效果

- onScreenObscured
场景加载到临界点 场景全黑状态 （这时可以框架会自动销毁上一个场景 加载下一个场景）
- onTransitionCompleted
场景加载完成事件