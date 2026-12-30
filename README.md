# AI 翻译助手 V1.0（Android）

## 当前功能
- 自动识别输入文字语言
- 选择目标语言（中文、英语、日语、韩语、法语、德语、西班牙语、意大利语、葡萄牙语、俄语）
- 设备端机器翻译（Google ML Kit）
- 复制翻译结果、清空内容
- 支持手机和平板布局

## 如何生成 APK
1. 在电脑安装 Android Studio（建议使用稳定版）和 Android SDK。
2. 解压本项目，在 Android Studio 中选择 **Open**，打开 `AITranslatorV1` 文件夹。
3. 等待 Gradle Sync 完成。首次同步需要联网下载 Gradle 插件和 ML Kit 依赖。
4. 连接安卓设备并开启开发者选项/USB 调试，或使用模拟器。
5. 选择 **Build > Build Bundle(s) / APK(s) > Build APK(s)**。
6. APK 通常生成在 `app/build/outputs/apk/debug/app-debug.apk`。

## 使用说明
- 输入或粘贴文字。
- 在“翻译成”中选择目标语言。
- 点击“开始翻译”。程序会自动识别原文语言。
- 首次使用某个语言组合时，需联网下载对应语言模型。
- ML Kit 的语言识别/翻译只支持其模型覆盖的语言；短文本、混合语言或拼写错误可能影响识别。

## 说明
这是 V1.0 源码工程，不是已经签名发布的 APK。构建 APK 需要 Android Studio/Android SDK 环境。应用没有内置云端大模型对话功能。


## 仅使用安卓平板构建 APK（GitHub Actions）
如果没有电脑，可以让 GitHub 云端代为编译：
1. 在平板浏览器打开 GitHub 并登录/注册账号。
2. 新建一个仓库（Repository），建议命名为 `AITranslatorV1`。
3. 解压 ZIP，在仓库页面使用 **Add file > Upload files** 上传项目中的全部文件和文件夹；务必保留 `.github/workflows/build-apk.yml` 的目录结构。若文件选择器隐藏点开头的 `.github` 文件夹，请先在文件管理器中开启显示隐藏文件。
4. 提交上传（Commit changes）到 `main` 分支。
5. 打开仓库的 **Actions** 页面，进入 **Build Android APK** 工作流，等待运行完成。
6. 打开成功的工作流运行记录，在 **Artifacts** 区域下载 `AITranslatorV1-debug-apk`。
7. 解压下载的 artifact ZIP，找到 `app-debug.apk`，点击安装。若系统询问是否允许浏览器/文件管理器安装应用，请只对你信任的文件来源按系统提示操作。

注意：
- GitHub Actions 会在云端编译，通常需要网络；首次构建会下载 Android 构建依赖。
- 不要把访问令牌、密码或其他个人密钥上传到仓库。
- 如果上传时看不到 `.github` 文件夹，先在文件管理器设置中打开“显示隐藏文件”。
- 此 APK 是 debug 测试包，不是面向公开发布的正式签名版本。
