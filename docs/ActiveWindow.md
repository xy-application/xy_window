# 激活与置顶窗口 (ActiveWindow)

将指定的软件窗口还原并激活到系统前台获取焦点，或调整其在屏幕多图层中的 Z-Order 覆盖关系（置顶 TopMost、取消置顶 NoTopMost、移到顶层 Top、移到底层 Bottom）。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **目标窗口 (`window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 待控制的目标窗口对象（推荐传入 `FindWindow` 产生的 `@wnd_1`；常用预设：`Foreground`）。
* **激活与层级模式 (`order`)**
  * 类型: `string`
  * 默认值: `"Foreground"`
  * 描述: 窗口控制模式：
    * `Foreground` / `Active`: **前台激活**（还原窗口并转移键盘输入焦点）
    * `TopMost`: **置顶悬浮**（常驻屏幕最顶层）
    * `NoTopMost`: **取消置顶**（恢复普通窗口图层）
    * `Top`: **移到顶层**（移至普通窗口最上方）
    * `Bottom`: **移到底层**（沉入屏幕最底图层）
* **超时时间 (毫秒) (`timeout_ms`)**
  * 类型: `number`
  * 默认值: `5000`
  * 描述: 查找或激活目标窗口的最长等待超时时间（毫秒，0 表示立即尝试）。

## 输出

* 类型: `Wnd`
* 描述: 成功处理的目标窗口对象 (`Wnd`)。可直接传递给后续操作使用。

## 使用示例

```json
{
    "tag": "ActiveWindow",
    "window": "@wnd_1",
    "order": "Foreground",
    "timeout_ms": 5000
}
```
