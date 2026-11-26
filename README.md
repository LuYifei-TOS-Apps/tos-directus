# Directus for TOS

Directus provides a data studio and HTTP API for managing collections and files. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. In Docker Manager, open a terminal in the Directus container. The bootstrapped administrator uses `admin@example.com`. The generated initial password is in the file `/directus/database/.admin-password`, readable only by the container account and administrators with Docker access.
2. Open Data Studio from the TOS desktop or visit `http://NAS_IP:19176/admin/` from a restricted network. Sign in and change the initial password in the account settings. For remote access, configure an authenticated TLS reverse proxy.
3. Create a collection in Data Model, add a field, then save a record in the Content module. Configure the access policies for users who need to work with it.
4. Back up the Docker volumes mounted at `/directus/database`, `/directus/uploads`, and `/directus/extensions`. The first contains SQLite and local credentials, so protect its backup. Verify the TOS data options before uninstalling or reinstalling.

The unlicensed Core tier sends usage reports to Directus. Read the [privacy policy](PRIVACY.md) before use.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。首个管理员邮箱为 `admin@example.com`。NAS 管理员可在 Docker 管理器的容器终端读取 `/directus/database/.admin-password`。在受限网络内打开 `http://NAS_IP:19176/admin/`，登录后修改初始密码。

在数据模型中创建集合和字段，然后在内容模块保存一条记录。根据实际用途配置访问策略。请备份挂载到 `/directus/database`、`/directus/uploads` 和 `/directus/extensions` 的 Docker 卷，保护含凭据的数据库备份，并在卸载前核对 TOS 数据选项。

Core 版本会向 Directus 发送使用统计。使用前请阅读[隐私政策](PRIVACY.md)。

[Upstream / 上游项目](https://github.com/directus/directus) · [MSCL-1.0-GPL license / 上游许可证](https://github.com/directus/directus/blob/v12.7.0/license)

[Privacy policy / 隐私政策](PRIVACY.md)
