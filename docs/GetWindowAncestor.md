# 获取祖先窗口 (GetWindowAncestor)

检索指定窗口的父窗口、根窗口或所有者窗口对象 (`Wnd`)。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **目标窗口 (`window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 待查找其父级或根窗口的子窗口对象或句柄（推荐传入由 FindWindow 生成的窗口变量，如 `@wnd_1`）。
* **关系类型 (`ancestor`)**
  * 类型: `string`
  * 默认值: `"Parent"`
  * 描述: 检索关系类型：
    * `Parent`: 直接父窗口 (GA_PARENT)
    * `Root`: 顶层根窗口 (GA_ROOT)
    * `RootOwner`: 顶层拥有者窗口 (GA_ROOTOWNER)

## 输出

* 类型: `Wnd`
* 描述: 返回查询到的祖先窗口对象。

## 使用示例

```json
{
    "tag": "GetWindowAncestor",
    "window": "@wnd_1",
    "ancestor": "Parent"
}
```
