# 小李Agent

Android 10 及以上的飞书和 Lark 单聊客户端。应用 ID 为 `com.cyeam.xiaoli`。小李Agent从手机直连对应平台的开放 API，账号授权、会话列表和消息均由所选平台提供。

正式版使用 Firebase Analytics 统计首次打开、会话和活跃情况。聊天内容、附件、位置和飞书账号均不作为统计事件或参数发送。

## 连接已有智能体

1. 首页会检测当前 Android 用户已安装并启用的客户端。只装了 Lark 或飞书时，点唯一的登录按钮即可。两者都装了时，选择与智能体已有单聊的那个平台。若都未安装，先安装任意一个，再返回小李Agent。
2. 小李Agent直接打开对应客户端。在开放平台选择你想聊天、且有权管理的智能体应用，核对权限并确认。也可以创建应用，再启用机器人并与它建立单聊。两个平台都从飞书账号服务申请注册确认码，Lark 租户的应用凭证由 Lark 签发。[官方注册流程](https://github.com/larksuite/cli/blob/main/internal/auth/app_registration.go)
3. 返回小李Agent，确认授权账号访问单聊。若平台提示链接已失效，可回到小李Agent点「获取新链接」。小李Agent查询所选应用的机器人身份，在账号可见的单聊中按对端类型和 ID 匹配，直接打开唯一匹配的对话。若还没有单聊，先在平台内与机器人发一条消息，再点「重新连接」。[获取机器人信息](https://open.larksuite.com/document/client-docs/bot-v3/obtain-bot-info) · [单聊对端字段](https://github.com/larksuite/cli/blob/main/skills/lark-im/references/lark-im-chat-list.md)
4. 小李Agent只在这个会话收发消息，打开会话期间每五秒刷新一次。重启会恢复已确认的会话。覆盖安装会沿用账号授权，并按应用身份重新核对旧版手选的会话。要换智能体，可在「更多」中断开连接后重新授权。

两个平台的应用凭证、用户令牌和已选会话分别用 Android Keystore 加密保存在本机。覆盖安装后会清除旧 Aily 渠道配置和 WebView 数据。连接现有单聊无需渠道 Token 或域名白名单。

申请的用户权限包括 `im:chat:read`（列出单聊）、`im:message:readonly` 和 `im:message.p2p_msg:get_as_user`（读取单聊）、`im:message` 和 `im:message.send_as_user`（以用户身份发送）、`im:resource`（上传附件）及 `offline_access`（续期）。开放平台按账号授予权限，小李Agent在客户端将消息请求限定到所选会话。[官方会话列表实现](https://github.com/larksuite/cli/blob/main/shortcuts/im/im_chat_list.go) · [官方设备授权实现](https://github.com/larksuite/cli/blob/main/internal/auth/device_flow.go)

## 图片、文件、文档、语音和位置

- 聊天页左侧显示智能体消息和头像，右侧显示自己的消息和头像。头像来自开放平台，暂时无法加载时显示名字首字。[用户资料字段](https://open.larksuite.com/document/uAjLw4CM/ukTMukTMukTM/reference/authen-v1/user_info/get) · [智能体头像字段](https://open.larksuite.com/document/client-docs/bot-v3/obtain-bot-info)
- 底部输入框支持展开和多行编辑。工具栏可插入表情、录音、选图和发送；点加号可选文件、文档和位置。
- 输入框上方的快捷命令取自当前飞书或 Lark 应用已发布版本的机器人菜单。点开分组后，点命令会以当前账号直接发给已连接的智能体，并保留草稿。重新打开会话会刷新，也可在「更多 → 刷新快捷菜单」手动更新。
- 读取菜单使用应用身份权限 `application:application:self_manage`。未启用菜单时按钮行自动隐藏。这里仅展示发送文字的菜单项及其分组，菜单读取失败时仍可正常聊天。[应用线上版本](https://open.larksuite.com/document/server-docs/application-v6/application/get-2.md) · [机器人菜单字段](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/application-v6/application-app_version/get.md)
- 图片、普通文件及本地文档从 Android 文件选择器选择。历史消息和图文中的图片会在气泡内显示，点图可放大，附件可保存到系统文件选择器指定的位置。云文档可作为链接分享，打开时沿用文档自身的访问权限。
- 录音使用 Ogg Opus，通过平台语音消息发送并在小李Agent内播放。已有的 WAV、MP3 等也可以作为文件发送。
- 位置通过「加号 → 当前位置」插入坐标和地图链接到草稿，点「发送」后才发出。收到的位置消息也可以打开地图链接。发出的是文本和链接。
- 作业卡片显示引用、标题、摘要和分页表格。点右下角箭头翻页，点被省略的单元格可查看全文。
- 发送成功后会自动滚到最新消息。李老师回应时，表情和名字一起显示在原消息气泡内，撤销后消失。长按消息打开底部面板，点快捷表情即可回应，再点自己的回应可撤销。快捷表情、输入面板和常见消息回应使用随 APK 打包的 [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji)，采用 [MIT 许可](app/src/main/assets/licenses/fluent-emoji.txt)。
- 面板支持引用回复、Pin / 移除 Pin、在本机置顶消息和添加任务。回复和 Pin 直接同步到当前会话。本机置顶保存于当前连接，点会话顶部可定位原消息。
- 添加任务时可修改标题，原消息作为备注，负责人为当前用户。首次使用若缺少权限，在应用后台开通并发布用户权限 `task:task:writeonly`，再点「授权添加任务」。

## 构建与测试

JDK 17 或 21、Android SDK 35：

```sh
./gradlew assembleDebug testDebugUnitTest lintDebug
./gradlew connectedDebugAndroidTest
python3 -m unittest discover -s scripts -p 'test_*.py'
```

Android 16 模拟器已验证从小李Agent直接唤起 Lark 客户端。设备测试使用本地 HTTPS 测试服务核对注册确认链接、机器人单聊的自动匹配与收发、图片和文件字节、录音及坐标。真实租户可复用的应用以及授权后可见的单聊，由平台按账号权限返回。

## 发布

正式包启动时检查 GitHub Release 的 `update.json`，也可以在首页或会话的「更多」菜单点「检查更新」。发现新版本后点「下载更新」，小李Agent在后台下载 APK，核对 SHA-256、包名、版本号和签名。下载完成后点「安装更新」，按 Android 系统提示确认覆盖安装。首次安装可能需要允许小李Agent安装应用。已发布的 0.0.8 和 0.0.9 仍会打开蒲公英，需通过旧入口覆盖安装一次带应用内更新的版本。0.0.7 及更早版本可从蒲公英手动覆盖安装。[蒲公英下载页](https://www.pgyer.com/xiaoli-android-2)

仓库 Secrets：`RELEASE_KEYSTORE_BASE64`、`RELEASE_STORE_PASSWORD`、`PGYER_API_KEY`。发布证书 alias 为 `xiaoli`，首次生成后必须保存，后续所有发布复用。

- 推送 main 或创建拉取请求会运行 `Android CI`，执行单测、Lint 和模拟器 UI 测试。
- CI 遇到 KVM 不可用、模拟器无法启动或 Android 桌面无响应且恢复失败时，会跳过设备测试并在运行摘要中标明原因。编译、单测、Lint 及已开始运行的设备测试失败都会阻止发布。
- 推送 `v0.2.0` 或 `0.2.0` 形式的标签会运行 `Android Release`，通过同一套验证后签名、上传蒲公英并发布 GitHub Release。
- 手动运行 `Android Release` 时填写 `major.minor.patch` 版本。

Release 包含 `xiaoli.apk`、SHA-256 和 `update.json`。versionCode 使用固定基数 1000001000 加发布工作流的 GITHUB_RUN_NUMBER，随版本标签和手动发布运行递增，为本机验证包保留低位编号，并避免同秒发布的版本冲突。每个 Release 只创建一次，重发请使用新版本。

本机签名材料存放在 `~/.config/xiaoli-droid/signing/`，不进入仓库。构建正式版：

```sh
export XIAOLI_KEYSTORE="$HOME/.config/xiaoli-droid/signing/xiaoli.jks"
export XIAOLI_STORE_PASSWORD="$(cat "$HOME/.config/xiaoli-droid/signing/password")"
./gradlew assembleRelease -PversionName=0.2.0 -PversionCode=YOUR_MONOTONIC_CODE
```
