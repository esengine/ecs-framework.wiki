# 如何开始使用
项目中包含一个demo项目可参照作为项目模板。

### 依赖库

[egret](https://www.egret.com/): 5.2.33(理论上5.x版本都支持)

[fairygui](https://www.fairygui.com/): 5.x

[long.js](https://github.com/esengine/egret-framework/releases): release中可下载 

### 依赖库使用
打开 egretProperties.json 在 `modules` 中写入

```json
{
      "name": "framework",
      "path": "./libs/framework"
},
{
      "name": "long",
      "path": "./libs/long"
},
{
      "name": "fairygui",
      "path": "./libs/fairygui"
}
```

在您的libs下应有这样的结构
```
-- libs
---- fairygui
------ fairygui.js
------ fairygui.d.ts
------ fariygui.min.js
---- framework
------ framework.js
------ framework.d.ts
------ framework.min.js
---- long
------ long.js
------ long.d.ts
------ long.min.js
```

### 初始化框架

框架的主要类为 SceneManager。

```ts
public static manager: SceneManager;

protected createChildren(): void {
    // ... 省略
    // 初始化框架管理器
    Main.manager = new SceneManager(this.stage);
}
```