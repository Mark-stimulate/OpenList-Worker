# 189CloudPC 与天翼云盘驱动

管理界面里的 `189CloudPC` 由 [`Cloud189Driver`](../189/driver.ts) 提供。在[后端存储分发](../../internal/op/storage.ts)中，`189cloudpc`、`189cloudapp` 和 `cloud189` 等别名都进入同一个驱动。

本目录保留独立的 [`Cloud189PCDriver`](driver.ts) 实现。修改已部署挂载的登录、目录读取或上传行为时，请先查看分发代码和 [`189/`](../189/) 下的实现与测试。
