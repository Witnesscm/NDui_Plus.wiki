# WeakAuras2 皮肤 常见问题

## 为什么 WeakAuras2 皮肤失效了?

WeakAuras2 团队加入了一些代码更改以阻止所有外部代码修改. [[代码提交详情](https://github.com/WeakAuras/WeakAuras2/commit/de7f8e29114bf52713d803251fdfdb12fda750e5)]

## 我可以继续使用这个皮肤吗?

当然可以! 只是每次在更新 WeakAuras2 之后你需要进行一点小小的代码修改.

### 修改方法

#### 步骤 1️⃣: 找到 WeakAuras2 文件夹中的 `RegionPrototype.lua`.

一般来说, 这个文件位于 `Interface\Addons\WeakAuras\RegionTypes`

#### 步骤 2️⃣: 使用记事本或者其他文本编辑器打开文件

右键这个文件 -> `打开方式` -> 记事本 (或是其他文本编辑器)

#### 步骤 3️⃣: 加上一行代码

在第 13 行, 即 `Private.regionPrototype = {};` 后加上一行 `WeakAuras.regionPrototype = Private.regionPrototype;`.

**修改前**
```lua
Private.regionPrototype = {};
...
```

**修改后**
```lua
Private.regionPrototype = {};
WeakAuras.regionPrototype = Private.regionPrototype;
...
```

#### 步骤 4️⃣: 保存文件并重载UI