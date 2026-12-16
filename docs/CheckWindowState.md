# 检查窗口状态 (CheckWindowState)

轻量级获取并检查指定窗口的核心形态与显示状态（是否存在、是否可见、是否最小化、是否最大化、是否处于前台激活）。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **目标窗口 (`window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 目标窗口对象或句柄。常用预设：`Foreground`, `Desktop`。

## 输出变量

* **`last_window_exists`** (`boolean`): 目标窗口在操作系统中是否存在 (`true`/`false`)
* **`last_window_visible`** (`boolean`): 窗口是否处于显示可见状态，非隐藏 (`true`/`false`)
* **`last_window_minimized`** (`boolean`): 窗口是否处于最小化状态 (`true`/`false`)
* **`last_window_maximized`** (`boolean`): 窗口是否处于最大化状态 (`true`/`false`)
* **`last_window_active`** (`boolean`): 窗口是否为当前前台活动焦点窗口 (`true`/`false`)

## 使用示例

```json
{
    "tag": "CheckWindowState",
    "window": "@wnd_1"
}
```
