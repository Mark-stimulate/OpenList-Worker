# AutoIndex 驱动

AutoIndex 将 Nginx 等服务器生成的 HTML 目录索引挂载为只读存储。它支持浏览子目录，并根据根地址和相对路径生成文件地址。

在管理界面添加 `AutoIndex` 存储，填写指向目录索引的 `url`。默认解析 `<pre>` 中的链接，兼容常见的 Nginx 索引格式。页面结构不同时，可分别设置 `item_xpath`、`name_xpath`、`size_xpath` 和 `modified_xpath`。通过 `ignore_file_names` 过滤条目，名称以换行或逗号分隔。

上传、移动、复制、重命名、新建目录和删除不可用。目录解析与配置默认值见[测试](driver.test.ts)，运行 `pnpm run test:drivers` 可执行驱动测试。
