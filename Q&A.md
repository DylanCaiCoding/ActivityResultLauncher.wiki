## 为什么实现了这么多启动器类？

可能有不少启动器类大家是用不到的，比如权限功能，多数人会用其它的权限库。这是因为 Activity Result API 已经实现了很多默认的协议类，只是顺便一起封装了。这也包含了拍照、选择图片等常用功能，需要用到的时候挺方便的。对于用不到的启动器类，开了混淆都会自动去掉。如果真的是不开混淆，可以选择手动拷贝需要的类，至少 [StartActivityLauncher](https://github.com/DylanCaiCoding/ActivityResultLauncher/blob/master/library/src/main/java/com/dylanc/activityresult/launcher/StartActivityLauncher.kt) 是必备的。