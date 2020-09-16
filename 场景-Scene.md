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

#### camera

每个场景有且仅有一个相机，相机为伪相机，框架中提供了几种常用相机以供使用。字段为 `camera`

- Camera ( 默认相机 )
- FollowCamera (跟随相机)

#### content

场景中提供了一个只读的资源管理器 `content` 用于管理场景的资源，当场景被卸载时用该管理器加载的资源也随之释放，第二个参数用于是否加载外部资源，示例：

```typescript
// 加载一张在 default.res.json中的map_png图片
let map = await this.content.loadRes("map_png", true);
// 加载一张外部图片
let extern_map = await this.content.loadRes("http://www.hyuan.org/map.png", false);
```

#### enablePostProcessing

是否开启后处理器 默认为 `true` 后处理器一般在场景转换前进行，目前框架没有对后处理器进行过多的支持。

#### entities

场景中所有的实体列表 

#### renderableComponents

场景中所有可参与渲染的组件列表

#### entityProcessors

场景中所有的实体处理器列表。通过`addEntityProcessor`、`removeEntityProcessor`、`getEntityProcessor` 等方法进行控制

#### _screenshotRequestCallback

用于场景截图（在设置了回调后的下一帧才进行截图），示例

```typescript
this._screenshotRequestCallback = (texture) => {
    // texture 为下一帧截图的图片 截图后该方法会自动销毁 texture需要用户自行销毁
};
```

#### _sceneComponents

场景中的场景组件。通过 `addSceneComponent`、`getSceneComponent`、`getOrCreateSceneComponent`、`removeSceneComponent` 等方法进行控制

#### _didiSceneBegin

在场景调用begin方法后执行onStart之前为true 在场景设置为end时为false

#### dynmaicBatch

场景是否启用动态合批。默认为false不启用，当启用时每次添加可渲染组件时场景会将静态组件进行合并至同一组下并设置cacheAsBitmap为true。组与组下所有组件可触摸状态为false。谨慎开启（drawcall过高时开启可有效降低）

#### optimizeCost

仅在dynmaicBatch为true时，该属性才能生效

> 在drawcall已经明显降低但是依旧掉帧的情况下设置为true可明显改善问题。原理：将所有静态组合并为一张renderTexture代替原有过多的组 如果遇到动态组则会开启新的一轮合并renderTexture。该方法会使所有触摸事件失效，谨慎开启