[![](https://www.jitpack.io/v/DylanCaiCoding/ActivityResultLauncher.svg)](https://www.jitpack.io/#DylanCaiCoding/ActivityResultLauncher) [![](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://github.com/DylanCaiCoding/ActivityResultLauncher/blob/master/LICENSE)

[Activity Result API](https://developer.android.com/training/basics/intents/result) 是官方用于替代 `startActivityForResult()` 和 `onActivityResult()` 的工具。但是 API 用起来并不是很友好，**所以本库能帮助你在尽可能多的场景用更简洁易用的代码来使用 Activity Result API，并且支持对项目用到 startActivityForResult() 的功能进行封装使用**。

## Feature

- 完美替代 `startActivityForResult()`
- 支持 Kotlin 和 Java 用法
- 支持协程用法
- 支持请求权限
- 支持拍照（已适配 Android 10）
- 支持录像（已适配 Android 10）
- 支持选择图片或视频
- 支持裁剪图片（已适配 Android 11）
- 支持打开蓝牙
- 支持打开定位
- 支持使用存储访问框架 SAF
- 支持选择联系人

## Gradle

在根目录的 build.gradle 添加：

```groovy
allprojects {
    repositories {
        // ...
        maven { url 'https://www.jitpack.io' }
    }
}
```

添加依赖：

```groovy
dependencies {
    implementation 'com.github.DylanCaiCoding:ActivityResultLauncher:1.1.0'
}
```

## Wiki

#### Kotlin 用法

- [基础用法](https://github.com/DylanCaiCoding/ActivityResultLauncher/wiki/基础用法-(Kotlin))

- [协程用法](https://github.com/DylanCaiCoding/ActivityResultLauncher/wiki/协程用法)

- [自定义启动器](https://github.com/DylanCaiCoding/ActivityResultLauncher/wiki/自定义启动器-(Kotlin))

#### Java 用法

- [基础用法](https://github.com/DylanCaiCoding/ActivityResultLauncher/wiki/基础用法-(Java))

- [自定义启动器](https://github.com/DylanCaiCoding/ActivityResultLauncher/wiki/自定义启动器-(Java))

#### 其它

- [Q&A](https://github.com/DylanCaiCoding/ActivityResultLauncher/wiki/Q&A)

## 更新日志

[Releases](https://github.com/DylanCaiCoding/ActivityResultLauncher/releases)