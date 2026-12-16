# 获取窗口锚点坐标 (GetWindowAnchorPoint)

快速获取窗口中心点、左上角、右上角（如关闭按钮）或自定义像素偏移处的屏幕物理坐标 (`Point`)。

## 平台与权限

* **支持平台**: `Windows`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **目标窗口 (`window`)**
  * 类型: `Wnd` / `string`
  * 默认值: `""`
  * 描述: 待获取坐标的目标窗口对象或引用（推荐传入由 `FindWindow` 产生的窗口变量 `@wnd_1`；常用预设：`Foreground`, `Desktop`）。
* **锚点方位 (`relative`)**
  * 类型: `string`
  * 默认值: `"Center"`
  * 描述: 空间基准锚点。可选预设：
    * `Center`: **窗口中心点**（默认无偏移）
    * `TopLeft`: **窗口左上角**
    * `TopRight`: **窗口右上角**
    * `TopRightClose`: **窗口右上角关闭按钮区域**（自动预设偏移 x=-20, y=15）
    * `BottomLeft`: **窗口左下角**
    * `BottomRight`: **窗口右下角**
* **X 坐标偏移 (`offset_x`)**
  * 类型: `number`
  * 默认值: `0`
  * 描述: 相对锚点的可选 X 轴像素偏移量（留空或 0 表示按锚点基准）。
* **Y 坐标偏移 (`offset_y`)**
  * 类型: `number`
  * 默认值: `0`
  * 描述: 相对锚点的可选 Y 轴像素偏移量（留空或 0 表示按锚点基准）。

## 输出

* 类型: `Point` (包含 `x`, `y` 的元组或坐标对象)
* 描述: 转换计算后的屏幕物理物理逻辑坐标，可直接传递给 `Click` 或 `MovePointer` 算子使用。

## 使用示例

```json
{
    "tag": "GetWindowAnchorPoint",
    "window": "@wnd_1",
    "relative": "Center",
    "offset_x": 0,
    "offset_y": 0
}
```
