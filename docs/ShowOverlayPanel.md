# 显示通用浮窗面板 (ShowOverlayPanel)

在屏幕光标处、屏幕中央或绑定窗口旁显示不抢夺前台焦点的四段式通用浮窗面板（顶部标题与图片、可勾选范围筛选控件、数据表格、操作按钮条），支持同 `window_id` 零闪烁原地刷新与同步阻塞等待回传强类型 `OverlayResult`。

## 平台与权限

* **支持平台**: `Cross-Platform`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **浮窗标识 (`window_id`)**
  * 类型: `string`
  * 默认值: `"default"`
  * 描述: 逻辑浮窗实例标识；相同 `window_id` 再次调用时原地刷新数据并保持用户拖拽后的窗口位置，支持多浮窗并存。
* **交互模式 (`interaction_mode`)**
  * 类型: `string`
  * 默认值: `"wait"`
  * 描述: `wait` 为同步等待用户点击按钮、关闭或超时后返回结果；`passive` 为非阻塞展示后立即返回。
* **定位锚点 (`anchor`)**
  * 类型: `string`
  * 默认值: `"cursor"`
  * 描述: 初始定位策略：`cursor`（鼠标旁防溢出定位）、`center`（当前显示器居中）、`attach_window`（吸附目标窗口）或 `"x,y"` 绝对屏幕坐标。
* **绑定目标窗口 (`target_window`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 可选绑定的目标软件/游戏窗口标题或变量引用；目标窗口切入后台时自动隐藏（或按 `close_on_blur` 自动关闭），切回前台自动恢复。
* **面板宽度 (`width`)**
  * 类型: `number`
  * 默认值: `380`
  * 描述: 浮窗逻辑宽度（像素，范围 `200` ~ `1200`）。
* **鼠标穿透 (`click_through`)**
  * 类型: `boolean`
  * 默认值: `false`
  * 描述: 开启后鼠标点击直接穿透至底层窗口（仅适用于 `passive` 模式或配置了 `timeout_ms > 0` 的提示型浮窗）。
* **目标切后台即关闭 (`close_on_blur`)**
  * 类型: `boolean`
  * 默认值: `false`
  * 描述: 为 `true` 时，一旦绑定的 `target_window` 失去前台焦点，立即关闭浮窗并唤醒 `wait` 返回 `closed = true`；为 `false` 时仅暂隐并在目标窗口重获焦点时恢复显示。
* **超时时间 (毫秒) (`timeout_ms`)**
  * 类型: `number`
  * 默认值: `0`
  * 描述: 等待交互的最长超时毫秒数（`0` 表示不超时）；超时触发时自动关闭浮窗并返回 `timed_out = true`。
* **标题 (`title`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第一段顶部标题文本（标题、副标题、图片全为空时自动折叠该段）。
* **副标题 (`subtitle`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第一段顶部副标题或物品稀有度/状态摘要文本。
* **预览图片 (`image`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第一段缩略预览图，支持本地图片路径、`data:image/...` Base64 或直接引用前置截图变量（如 `${capture_1}`）。
* **交互控件 JSON (`controls`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第二段动态筛选控件 JSON 数组字符串（如 `[{"id":"mod_phys","label":"+155% 物理伤害","checked":true,"min":140}]`），留空自动隐藏。
* **表格列头 (`columns`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第三段数据表格表头，支持逗号分隔简写（如 `价格,时间,状态`）或 JSON 列定义数组。
* **表格数据行 (`rows`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第三段二维表格行数据，支持二维 JSON 数组（单元格兼容纯字符串或 `{"text":"在线","color":"#34C759","badge":"直密"}`）或多行逗号/制表符文本，留空自动隐藏。
* **底部操作按钮 (`buttons`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 第四段操作按钮定义，支持逗号分隔简写（如 `按勾选重查,打开官方市集,关闭`）或 JSON 按钮对象数组。

## 输出

* 类型: `OverlayResult`
* 描述: 返回强类型 `xy.OverlayResult` 领域对象，下游可直接引用 `${overlay_1.action}`、`${overlay_1.values_json}`、`${overlay_1.values}`、`${overlay_1.closed}`、`${overlay_1.timed_out}` 与 `${overlay_1.superseded}`。

## 使用示例

```json
{
    "tag": "ShowOverlayPanel",
    "window_id": "poe2_pc",
    "interaction_mode": "wait",
    "anchor": "cursor",
    "target_window": "Path of Exile 2",
    "width": 380,
    "title": "裂心 专家瓦尔巨斧",
    "subtitle": "物理 DPS: 642.5 | 元素 DPS: 0",
    "columns": "价格,上架时间,卖家状态",
    "rows": "[[\"15 崇高石\",\"2分钟前\",{\"text\":\"在线\",\"color\":\"#34C759\"}]]",
    "buttons": "按勾选重查,打开官方市集,关闭"
}
```
