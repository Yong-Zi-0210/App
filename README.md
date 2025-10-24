### 项目描述

这是一个基于前端框架 ReactNative 开发的 App,兼容 ios 和 android 系统

### 开发流程

## 前端环境

nodejs 版本要求 >= 20.19.4
前端依赖包管理工具推荐使用 yarn
react 19
react-native 0.82

## ios 环境搭建

xcode

## android 环境搭建

AndroidStudio + OPenJDK(zulu@17)

## 安卓正式打包流程

1. 进入 android 目录：

   ```sh
   cd android
   ```

2. 生成签名证书（仅首次需要）：

   ```sh
   keytool -genkeypair -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
   ```

   按提示设置密码，生成的 my-release-key.keystore 放到 android/app 目录下。

3. 配置签名（编辑 android/app/build.gradle）：
   在 `android { ... }` 里添加：

   ```gradle
   signingConfigs {
       release {
           storeFile file('my-release-key.keystore')
           storePassword '你的密码'
           keyAlias 'my-key-alias'
           keyPassword '你的密码'
       }
   }
   buildTypes {
       release {
           signingConfig signingConfigs.release
           minifyEnabled false
           shrinkResources false
           proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
       }
   }
   ```

4. 打包 APK（release）：

   ```sh
   ./gradlew assembleRelease
   ```

   生成的 APK 路径：android/app/build/outputs/apk/release/app-release.apk

5. 打包 AAB（Google Play 推荐）：

   ```sh
   ./gradlew bundleRelease
   ```

   生成的 AAB 路径：android/app/build/outputs/bundle/release/app-release.aab

6. 上传 APK/AAB 到应用市场或直接分发。
