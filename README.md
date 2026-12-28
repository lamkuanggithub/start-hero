# 泡泡英语 Android 项目

## 打开和生成 APK

### GitHub Actions 云端构建

项目已附带 `.github/workflows/build-apk.yml`，可以在 GitHub 云端构建 APK，无需在本机安装 Android Studio 或 Android SDK。

1. 在 GitHub 新建自己的仓库，将本项目文件上传到仓库根目录（先解压本 ZIP，再上传里面的项目文件）。
2. 打开仓库的 **Actions** 页面，选择 **Build Android APK**。
3. 点击 **Run workflow**，选择分支并运行。
4. 等待工作流完成，在运行页面底部的 **Artifacts** 下载 `PaoPaoEnglish-debug-apk`，解压后得到 `app-debug.apk`。

工作流也会在推送 Android 工程相关文件时自动构建。Actions 构建产物保留 7 天；需要时重新运行即可。

### Android Studio 本机构建

1. 在 Android Studio 中打开本目录。
2. 将 Gradle JDK 设为 JDK 17，并安装 Android SDK Platform 35。
3. 完成 Gradle Sync 后连接手机并点 Run。
4. 要生成安装包，在 Build 菜单选择 Build APK(s)。

项目使用 Android Gradle Plugin 8.6.1 和 Gradle 8.7。设备最低支持 Android 6.0（API 23）。

## 项目内容

网页、800 个词条、120 句日常口语和内置备用发音都在 app/src/main/assets/index.html 中。页面和音频无需网络加载。学习进度保存在应用 WebView 的本机存储中。

跟读录音会在用户开始练习时请求录音权限。语音识别依赖设备 WebView 的支持，部分设备或识别服务需要联网。

## 更新网页

将新版网页保存为 app/src/main/assets/index.html，再重新构建 APK。
