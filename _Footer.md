# WeakAuras2 Skins FAQ

## Why the WeakAuras2 Skin no longer works?

WeakAuras2 Team make some changes on code to block all external code changes. [[the commit](https://github.com/WeakAuras/WeakAuras2/commit/de7f8e29114bf52713d803251fdfdb12fda750e5)]

## Can I make it to work again?

Yes, you can! But you need to do a tiny code change each time after WeakAuras updating.

### Solution

#### Step 1️⃣: Find the `Init.lua` inside WeakAuras2 folder.

Generally, it should locate in `YOUR_WOW_INSTALL_FOLDER\_retail_\Interface\Addons\WeakAuras`

#### Step 2️⃣: Open the file with notepad or other text editor

Right click the file -> `Open with ...` -> Notepad (or other text editor)

#### Step 3️⃣: Add the line

Add `WeakAurasPrivate = Private` between Line 2 and Line 3.

**BEFORE**
```lua
--- @type string, Private
local AddonName, Private = ...
WeakAuras = {}
WeakAuras.L = {}
...
```

**AFTER**
```lua
--- @type string, Private
local AddonName, Private = ...
WeakAurasPrivate = Private
WeakAuras = {}
WeakAuras.L = {}
...
```

#### Step 4️⃣: Save the file
