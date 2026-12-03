# ProtonDrive 驱动

ProtonDrive 挂载 Proton Drive，支持浏览目录、解密下载、新建目录、重命名和删除。移动、复制和上传尚未实现。

在管理界面添加 `ProtonDrive` 存储并填写账号邮箱和密码。如果账号启用了两步验证，登录时还需填写验证码。默认挂载共享根目录，也可以通过 `root_folder_id` 指定起点。

文件名和文件内容由 [Worker 端驱动](driver.ts)解密。维护该驱动时，可从[加密测试](crypto.test.ts)和 [SRP 测试](srp.test.ts)核对本地行为，使用 `pnpm run test:drivers` 运行驱动测试。
