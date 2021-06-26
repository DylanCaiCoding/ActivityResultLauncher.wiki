### 1. 创建对应的 Launcher 对象

在 Activity 或 Fragment 创建对应的对象，需要注意创建对象的时机需要在 `onStart()` 之前。例如调用拍照：

```kotlin
private val takePictureLauncher = TakePictureLauncher(this)
```

支持以下功能：

- 请求单个权限——[RequestPermissionLauncher]()
- 请求多个权限——[RequestMultiplePermissionsLauncher]()
- 拍照预览，只返回 Bitmap ——[TakePicturePreviewLauncher]()
- 调用系统相机拍照——[TakePictureLauncher]()
- 调用系统相机录像——[TakeVideoLauncher]()
- 选择单个图片、视频、音频，已适配 Android 10 ——[GetContentLauncher]()
- 选择多个图片、视频、音频，已适配 Android 10 ——[GetMultipleContentsLauncher]()
- 裁剪图片，已适配 Android 11 ——[CropPictureLauncher]()
- 创建文档——[CreateDocumentLauncher]()
- 打开单个文档——[OpenDocumentLauncher]()
- 打开多个文档——[OpenMultipleDocumentsLauncher]()
- 打开文档目录——[OpenDocumentTreeLauncher]()
- 选择联系人——[PickContactLauncher]()
- 替代 `startActivityForResult()` ——[StartActivityLauncher]()
- 替代 `startIntentSender()` ——[StartIntentSenderLauncher]()
- 开启蓝牙——[EnableBluetoothLauncher]()
- 开启 GPS 定位——[EnableLocationLauncher]()


### 2. 调用 Launch 方法

#### 请求单个权限

```kotlin
requestPermissionLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION,
  onGranted = {
    // 已同意
  },
  onDenied = {
    // 已彻底拒绝，不会再弹出授权弹框，需要引导用户到设置里授权该权限
  },
  onExplainRequest = {
    // 被拒绝了，但是可以弹框解释为什么要获取该权限
  }
)
```

#### 请求多个权限

```kotlin
requestMultiplePermissionsLauncher.launch(
  Manifest.permission.ACCESS_FINE_LOCATION,
  Manifest.permission.READ_EXTERNAL_STORAGE,
  onAllGranted = {
    // 已全部同意
  },
  onDenied = { deniedList ->
    // 已彻底拒绝，不会再弹出授权弹框，需要引导用户到设置里授权该权限
  },
  onExplainRequest = { deniedList ->
    // 被拒绝了，但是可以弹框解释为什么要获取该权限
  }
)
```

#### 拍照

调用系统相机拍照，保存到应用缓存目录：

```kotlin
takePictureLauncher.launch { uri, file ->
  if (uri != null && file != null) {
    // 上传文件等操作后建议把文件删除，调用 file.delete()
  }
}
```

如果需要拍照保存到系统相册：

```kotlin
val uri = contentResolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, ContentValues())
takePictureLauncher.launch(uri) { takeSuccess ->
  if (takeSuccess) {
    // 拍照成功
  }
}
```

#### 拍照预览

调用系统相册拍照后返回 Bitmap，仅仅用作展示。

```kotlin
takePicturePreviewLauncher.launch { bitmap ->
  if (bitmap != null) {
    imageView.setImageBitmap(bitmap)
  }
}
```

#### 录像

调用系统相机录像，保存到应用缓存目录：

```kotlin
takeVideoLauncher.launch { uri, file ->
  if (uri != null && file != null) {
    // 上传文件等操作后建议把文件删除，调用 file.delete()
  }
}
```

如果需要录像保存到系统相册：

```kotlin
val uri = contentResolver.insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, ContentValues())
takeVideoLauncher.launch(uri) { takeSuccess ->
  if (takeSuccess) {
    // 录像成功
  }
}
```

#### 选择图片、视频、音频

```kotlin
getContentLauncher.launchForImage(
  onActivityResult = { uri, file ->
    if (uri != null && file != null) {
      // 上传文件等操作后建议把文件删除，调用 file.delete()
    }
  },
  onPermissionDenied = {
    // 已彻底拒绝读取权限，不会再弹出授权弹框，需要引导用户到设置里授权该权限
  },
  onExplainRequestPermission = {
    // 被拒绝了读取权限，但是可以弹框解释为什么要获取该权限
  }
)
```

#### 开启蓝牙

由于蓝牙功能需要 GPS 定位（到底是不是系统 bug？），除了打开蓝牙，还会需要授权定位权限和确保定位已打开才能正常使用，所以增加以下用法。

```kotlin
enableBluetoothLauncher.launchAndEnableLocation(
  "为保证蓝牙正常使用，请开启定位",  // 手机未开启定位时，会跳转设置页面，并吐司该字符串
  onLocationEnabled= { enabled ->
    if (enabled) {
      // 已开启了蓝牙，并且授权了位置权限和打开了定位
    }
  },
  onPermissionDenied = {
    // 已彻底拒绝位置权限，不会再弹出授权弹框，需要引导用户到设置里授权该权限
  },
  onExplainRequestPermission = {
    // 被拒绝了位置权限，但是可以弹框解释为什么要获取该权限
  }
)
```