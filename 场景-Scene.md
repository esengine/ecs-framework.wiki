每个场景中都应该有一个默认的场景，框架提供了 `es.Scene` 基类，一旦您添加了第一个场景后，场景中将始终保持有且仅有一个场景被激活。

每个场景切换时有特殊的 SceneTransition 类帮助过渡场景。引擎默认提供了一些简单方便的场景过渡

你也可以自己通过继承 SceneTransition来实现自己的过渡效果

### 第一个场景

新建一个场景类 继承 Scene

```ts
class MainScene extends es.Scene {

}
```

#### 生命周期

- initialize

在构造器初始化完毕时调用

```typescript
public initialize(){
    super.initialize();
}
```



- onStart
  当场景被设置为当前场景时调用

```typescript
public async onStart(){
    super.onStart();
}
```



- onActive
  场景由deactive变为active时调用（一般用于重新获得焦点）

```typescript
public onActive(){ 
	super.onActive();
}
```



- onDeactive
  场景失去焦点时调用

```typescript
public onDeactive(){
    super.onDeactive();
}
```



- unload
  场景被移除时 用于卸载资源

```typescript
public unload(){
    super.unload();
}
```



- update
  每帧都触发

```typescript
public update(){
    super.update();
}
```



#### 场景过渡 SceneTransition

场景过渡用的十分频繁 为了方便使用 场景中提供了一些回调帮助您控制过渡效果

- onScreenObscured
  场景加载到临界点 场景全黑状态 （这时可以框架会自动销毁上一个场景 加载下一个场景）
- onTransitionCompleted
  场景加载完成事件



### 场景设计

#### entities

场景中所有的实体列表 

#### renderableComponents

场景中所有可参与渲染的组件列表

#### entityProcessors

场景中所有的实体处理器列表。通过`addEntityProcessor`、`removeEntityProcessor`、`getEntityProcessor` 等方法进行控制

#### _sceneComponents

场景中的场景组件。通过 `addSceneComponent`、`getSceneComponent`、`getOrCreateSceneComponent`、`removeSceneComponent` 等方法进行控制

#### _didiSceneBegin

在场景调用begin方法后执行onStart之前为true 在场景设置为end时为false