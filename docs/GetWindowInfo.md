# 获取窗口综合信息 (GetWindowInfo)

多维元数据综合检视算子：一次性读取并返回目标窗口的综合属性（包含句柄 HWND、标题、类名、PID、进程名、屏幕绝对坐标 Rect、显隐及最大化/最小化形态）。（提示：若仅仅需要快速读取标题，建议使用轻量级只读原子 [GetWindowCaption](GetWindowCaption.md)）。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **目标窗口 (`window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 目标窗口对象或引用（推荐传入 FindWindow 产生的窗口变量 `@wnd_1`；常用预设：`Foreground`）。

## 输出

* 类型: `object`
* 描述: 包含窗口完整属性信息的结构化对象，并自动注入上下文变量（`last_window_title`, `last_window_pid`, `last_window_process` 等）。

## 使用示例

```json
{
    "tag": "GetWindowInfo",
    "window": "@wnd_1"
}
```
