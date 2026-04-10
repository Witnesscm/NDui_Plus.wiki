# WeakAuras2 皮肤 常见问题

## 为什么 WeakAuras2 皮肤失效了?

WeakAuras2 团队加入了一些代码更改以阻止所有外部代码修改. [[代码提交详情](https://github.com/WeakAuras/WeakAuras2/commit/de7f8e29114bf52713d803251fdfdb12fda750e5)]

## 我可以继续使用这个皮肤吗?

你可以安装 [[WeakAurasPatched](https://github.com/Witnesscm/WeakAurasPatched)] 来继续使用WA皮肤，或者每次更新后手动修改代码.

### 安装 WeakAurasPatched (推荐)

[下载安装](https://github.com/Witnesscm/WeakAurasPatched/wiki/%E4%B8%8B%E8%BD%BD)

### 手动修改代码 (不推荐)

#### 步骤 1️⃣: 找到 WeakAuras2 文件夹中的 `Init.lua`.

一般来说, 这个文件位于 `Interface\Addons\WeakAuras`

#### 步骤 2️⃣: 使用记事本或者其他文本编辑器打开文件

右键这个文件 -> `打开方式` -> 记事本 (或是其他文本编辑器)

#### 步骤 3️⃣: 加上一行代码

在 `WeakAuras = {}` 后加上一行 `WeakAuras.Private = Private`.

**修改前**
```lua
---@class WeakAuras
WeakAuras = {}
...
```

**修改后**
```lua
---@class WeakAuras
WeakAuras = {}
WeakAuras.Private = Private
...
```

#### 步骤 4️⃣: 保存文件并重载UI