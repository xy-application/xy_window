# 枚举所有窗口 (EnumWindows)

批量枚举获取电脑当前打开的所有匹配条件的窗口列表集合 (`Wnds`)，支持父窗口限定、标题过滤、类名过滤、进程名过滤、可见性筛选及多种空间物理位置与层叠排序方式（用于循环遍历或多窗口处理；如需查找单目标窗口，请使用 `FindWindow`）。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **父窗口 (`parent_window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 父窗口对象或句柄。留空时枚举所有顶层窗口。常用预设：`Desktop`, `Foreground`。
* **窗口标题过滤 (`caption`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 根据窗口标题过滤（支持通配符 `*`，如 `*记事本*`），留空不限制标题。
* **窗口类名过滤 (`window_class`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 根据窗口类名过滤（如 `Notepad`, `Chrome_WidgetWin_1`），留空不限制类名。
* **进程名称过滤 (`process_name`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 根据窗口所属进程可执行文件名过滤（如 `notepad.exe`, `msedge.exe`），留空不限制进程名。
* **可见性筛选 (`visible`)**
  * 类型: `string`
  * 默认值: `"all"`
  * 描述: 窗口可见性筛选条件：`all` (全部窗口), `visible` (仅可见窗口), `hidden` (仅隐藏窗口)。
* **排序规则 (`sort_direction`)**
  * 类型: `string`
  * 默认值: `"ZOrder"`
  * 描述: 窗口排序规则：
    * `ZOrder`: **Z 轴前台优先**（按照 Windows 前台焦点层级，最常用）
    * `LeftToRight`: **屏幕物理位置从左到右**（X 坐标递增优先，横向多窗口首选）
    * `TopToBottom`: **屏幕物理位置从上到下**（Y 坐标递增优先，纵向多窗口首选）
    * `RightToLeft`: **屏幕物理位置从右到左**
    * `BottomToTop`: **屏幕物理位置从下到上**

## 输出

* 类型: `Wnds` (`Array` of `Wnd`)
* 描述: 满足过滤与排序条件的窗口对象集合列表 (`Wnds`)，可用于循环遍历处理各窗口句柄。

## 使用示例

```json
{
    "tag": "EnumWindows",
    "parent_window": "Desktop",
    "caption": "*记事本*",
    "window_class": "",
    "process_name": "notepad.exe",
    "visible": "visible",
    "sort_direction": "LeftToRight"
}
```
