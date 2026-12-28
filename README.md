# 记元 · Android

> **本仓库已搬到 [origo-money](https://github.com/miloquinn/origo-money)。** 服务端、网页和手机客户端现在都在那里维护，这里只读保留。
> 源码在 [android-native](https://github.com/miloquinn/origo-money/tree/main/android-native)，点星和提问题也请到新仓库。

用手机随手记，用浏览器核对同一本账。Jetpack Compose 原生客户端，支持 Android 8 及以上。可以登录官方服务，也能直连自己的服务器。

[部署服务端和网页](https://github.com/miloquinn/origo-money/blob/main/SelfHost.md) · [第一次记账](https://github.com/miloquinn/origo-money/blob/main/docs/guide.md) · [iOS 版](https://github.com/miloquinn/origo-money-ios)

| 月度总览 | 深色明细 | 对话记账 |
| --- | --- | --- |
| ![Android 总览显示月度净支出与结余](docs/images/overview.png) | ![Android 深色模式下按日期查看流水](docs/images/ledger.png) | ![一条消息拆出支出和待收款两笔草稿](docs/images/chat.png) |

以上为模拟器里的演示数据。点总览里的账本名，分开记录个人和公司开支。点[年账单](docs/images/year.png)，按月份查看支出、收入和结余。

## 连上自己的服务器

1. 在手机浏览器打开自建站，确认已配置 HTTPS 并开通账号。管理员可在网页邀请成员。
2. 如已登录，先保存草稿，到「设置」退出。登录页底部点「更换 → 自建」，输入 `https://money.example.org` 这样的站点根地址，末尾不要加 `/api`，点「使用」。
3. 检查域名，用本地账号登录或点「邀请码注册」。在网页选择同一账本和月份，刷新即可核对手机保存的流水。

切回「官方」后用元知账号重新登录。切站不自动迁移流水，凭据、安装标识和模型配置按站点隔离。在新站使用智能体时需重新授权。

## 记账和对账

- 点「＋」手动记账。也可以打开「对话」，试试「买相机花了 3800，旧机卖了 1500 还没到账」。核对两笔草稿后分别保存，未到账的部分暂不计入收入。
- 在「设置 → 导入账单」选择解压后的 CSV 或单工作表 XLSX。先预览相似流水和退款再确认，详见[导入示例](https://github.com/miloquinn/origo-money/blob/main/docs/guide.md)。
- 先切换到目标账本，再进入「设置 → MCP 接入」，为每个智能体单独选择授权月份和有效期。只查账时保持只读，详见 [MCP 指南](https://github.com/miloquinn/origo-money/blob/main/AgentAPI.md)。

## 识图和模型

在「对话」顶部点模型名。手机识图用 ML Kit 在本机识别截图，将识别文字、问题和近期对话发给当前记元服务。仅官方站的元知账号可以用元知 AI，首次使用且没有既有配置时默认选中。自建站要用模型时，在「自定义」填写兼容的 HTTPS API 根地址、模型名和个人 Key。配置由系统密钥库保护。手机直连指定模型，主动发送的内容包括问题、近期对话及所选图片。

更换模型前清空对话并移除待发图片。[查看配置示例与排错](https://github.com/miloquinn/origo-money/blob/main/docs/connect.md)。

## 从源码运行

准备 JDK 21 和 Android SDK 36，设置 `ANDROID_HOME` 或在本机 `local.properties` 中指定 `sdk.dir`。在仓库根目录执行以下命令。

```sh
./gradlew --max-workers=2 :app:testDebugUnitTest :app:assembleDebug
```

先按[本机开发指南](https://github.com/miloquinn/origo-money/blob/main/docs/development.md)启动临时演示服务，在网页创建测试账号。用 Android Studio 打开本仓库，在 Android 模拟器运行 Debug 并登录。默认服务地址为 `http://10.0.2.2:4297/api`，其中 `10.0.2.2` 指向开发机。

要连接开发机上的隔离 Docker 实例，构建时可加 `-PmoneyApi=http://10.0.2.2:4296/api`。仅用合成数据。Release 默认使用官方站，仓库不含签名材料。

## 维护入口

[Api.kt](app/src/main/java/xin/origo/money/Api.kt) 处理网络和凭据，[MoneyModel.kt](app/src/main/java/xin/origo/money/MoneyModel.kt) 管理会话与切站，[Integration.kt](app/src/main/java/xin/origo/money/Integration.kt) 管理模型配置、识图和发送。第三方许可见 [Mochi Compose](app/src/main/assets/licenses/)。项目代码和品牌素材的分发授权待确认。
