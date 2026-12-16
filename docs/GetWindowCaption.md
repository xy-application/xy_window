# 获取窗口标题 (GetWindowCaption)

轻量级只读原子算子：仅极速读取指定窗口的当前标题栏文本（与 `SetWindowCaption` 读写配套，属于微秒级纯读算子，无额外元数据开销）。若需要同时查询 PID、进程名或屏幕边界，请使用 [GetWindowInfo](GetWindowInfo.md)。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限

## 运行参数

* **目标窗口 (`window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 目标窗口对象、标题表达式或句柄（推荐传入 FindWindow 生成的 `@wnd_1`；常用预设：`Foreground`）。

## 输出

* 类型: `string`
* 描述: 读取到的窗口当前标题栏文本内容。

## 使用示例

```json
{
    "tag": "GetWindowCaption",
    "window": "@wnd_1"
}
```
