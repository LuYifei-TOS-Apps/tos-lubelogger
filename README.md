# LubeLogger for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open LubeLogger from the TOS desktop or visit `http://<NAS IP>:19255` on a trusted network. On first start, the package creates an `admin` login. Read the generated password from `data/lube/.tos-admin-password` in the TOS application data directory. Keep the file private.

Add a vehicle in the garage, then open its service records to record maintenance costs and mileage. The directories `data/lube` and `data/keys` hold your garage data and login keys. Stop the service before backing up these directories. Back them up before uninstalling with **Delete data**.

[Upstream documentation](https://docs.lubelogger.com/) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应 NAS 架构的安装包。从 TOS 桌面打开 LubeLogger，或在可信网络访问 `http://<NAS IP>:19255`。首次启动会创建 `admin` 账号。请在 TOS 应用数据目录的 `data/lube/.tos-admin-password` 读取生成的密码，并妥善保管该文件。

在车库添加车辆后，打开该车辆的保养记录，录入保养费用和里程。`data/lube` 和 `data/keys` 分别保存车库数据和登录密钥。请在停止服务后备份这两个目录，并在选择删除数据卸载前保存备份。

[上游使用文档](https://docs.lubelogger.com/) · [隐私政策](PRIVACY.md)
