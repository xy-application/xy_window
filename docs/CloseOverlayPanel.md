# 关闭通用浮窗面板 (CloseOverlayPanel)

显式关闭指定 `window_id` 的通用浮窗面板，或传入 `"all"` 一键关闭当前全部活动通用浮窗并唤醒挂起中的同步等待节点。

## 平台与权限

* **支持平台**: `Cross-Platform`
* **权限要求**: 普通用户权限（无需管理员提权）

## 运行参数

* **浮窗标识 (`window_id`)**
  * 类型: `string`
  * 默认值: `"default"`
  * 描述: 待关闭的浮窗 `window_id`；传入 `"all"`（不区分大小写）时关闭当前所有活动浮窗面板。

## 输出

* 类型: `Bool`
* 描述: 关闭指令发送成功返回 `true`。

## 使用示例

```json
{
    "tag": "CloseOverlayPanel",
    "window_id": "poe2_pc"
}
```
