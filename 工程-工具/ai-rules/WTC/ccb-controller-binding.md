# CCB 控件访问规范

**适用范围**: 仅 WorldTourCasino 主项目（`src/` 与 `res_*/flavor/js_src/` 中加载 ccb 的代码，以及 CocosBuilder 资源）

**触发条件**: 编写或修改加载 ccb 的代码、给 ccb 增加入口/按钮/提示、需要在代码里读写 ccb 内的节点时

---

## 核心规则

**不要遍历子节点查找控件。** 能通过「ccb 绑定 `jsController` + 成员变量」拿到的节点，一律这样做。

| 做法 | 结论 |
| --- | --- |
| ccb 根节点设置 `jsController`，需要操作的节点绑定成员变量，代码里 `node.controller._xxx` | ✅ 标准做法 |
| 内嵌 ccb 绑定成员变量（如 `_ccbTip`），再通过其 `controller` 访问内部成员 | ✅ 标准做法 |
| `getChildren()` 递归找 `LabelBMFont` / `Sprite` | ❌ 禁止 |
| `getChildByTag`、按下标 `children[0].children[1]` 取节点 | ❌ 禁止 |
| `instanceof cc.LabelBMFont` 之类按类型筛选 | ❌ 禁止 |

### 原因

- 遍历依赖节点层级与顺序，美术调整 ccb 结构后代码静默失效，且没有任何报错
- 成员变量在 ccb 里显式声明，`__check__` 会记录绑定变化，改动可审查
- 绑定后访问是 O(1)，不需要每次遍历

---

## ccb 侧做法

### 1. 根节点设置 jsController

| 场景 | jsController |
| --- | --- |
| 只需要访问节点、没有业务逻辑 | `SmartCCBController`（无需注册，加载时自动提供） |
| 更轻量、不需要事件/定时器等能力 | `BaseCCBController`（同样自动提供） |
| 有业务逻辑（点击、刷新、监听事件） | 业务 controller，加载前必须注册（见下文） |

### 2. 需要操作的节点绑定成员变量

- CocosBuilder 中给节点设置 Code Connection：Doc root var（`memberVarAssignmentType = 1`）
- 命名遵循现有习惯：下划线开头 + 类型前缀，如 `_lbTip`（文字）、`_spIcon`（图片）、`_ccbTip`（内嵌 ccb）、`_btn`（按钮）
- 点击回调使用按钮的 block 绑定到 `onXxxClicked`，不要在代码里自己给按钮加监听

### 3. 修改已有 ccb 前先确认使用方

给已有 ccb 补 controller 或成员变量，会影响所有引用它的地方：

```bash
# 在资源仓库中查找引用该 ccb 的其他 ccb
grep -rl "hr_entrance_unlocked" --include=*.ccb oldvegas/Resources
# 在主项目中查找代码引用
grep -rn "hr_entrance_unlocked" src res_*/flavor/js_src
```

只增加 controller / 成员变量、不改节点结构和时间线时，对其他使用方没有影响（旧使用方没有 controller 时，代码里不会访问 `node.controller`）。

### 4. 修改后更新 `__check__`

资源仓库的 `__check__/*.txt` 记录每个 ccb 的 controller、时间线与绑定变量，修改 ccb 后重新生成：

```bash
cd WorldTourCasinoResource/PlugIns
python2 checkCCBTagAndBind.py <ccb 绝对路径> 1
```

---

## 代码侧做法

### 正例

```javascript
// ccb: hr_entrance_unlocked.ccb
//   根节点 jsController = SmartCCBController
//   文案 label 绑定成员变量 _lbTip
// ccb: lobby_bottom_ui_icon_badge.ccb
//   内嵌 hr_entrance_unlocked.ccb，绑定成员变量 _ccbTip

LobbyBottomMenuIconController.prototype.setTipText = function (text) {
    if (!text || !cc.sys.isObjectValid(this._ccbTip) || !this._ccbTip.controller) return;
    game.nodeHelper.setNodeText(this._ccbTip.controller._lbTip, text);
};
```

### 反例

```javascript
// ❌ 递归找 label：ccb 结构一变就失效
var findLabel = function (node) {
    if (node instanceof cc.LabelBMFont) return node;
    var children = node.getChildren();
    for (var i = 0; i < children.length; i++) {
        var label = findLabel(children[i]);
        if (label) return label;
    }
    return null;
};
```

---

## controller 注册

ccb 的 `jsController` 在加载时必须能找到对应 controller，否则抛出 `Can not find controller`：

- `SmartCCBController`、`BaseCCBController`：`Util.loadNodeFromCCB` / `resourceHelper.getNodeSimple` 加载时自动提供，无需注册
- 业务 controller：按项目惯例，在 `createFromCCB` 里 `registerController` → 加载 → `unRegisterController`
- 在 `onEnter` 等加载之后的时机动态加载入口 ccb 时，`createFromCCB` 的注册窗口已经关闭，需要在动态加载前重新注册、加载完再反注册（参见 `LobbyBottomBarController.buildMenus`）

---

## 检查清单

- [ ] 代码里没有为了找控件而遍历、按 tag、按下标、按类型筛选节点
- [ ] 需要操作的节点都在 ccb 里绑定了成员变量，并且命名符合习惯
- [ ] ccb 根节点已设置 `jsController`，业务 controller 在加载前已注册
- [ ] 修改已有 ccb 前已确认其他使用方不受影响
- [ ] 已重新生成 `__check__` 并检查绑定变化

---

**最后更新**: 2026-12-09
**维护者**: WorldTourCasino Team
