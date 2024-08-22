## 將已編譯好的 `.so` 二進制文件集成到 `Android Studio` 工程中

### 將 .so 文件放入適當的目錄
創建一個 `jniLibs` 目錄（如果尚未存在），並將 `.so` 文件放入對應的子目錄中。例如，對於 `armeabi-v7a` 架構，路徑應為 `app/src/main/jniLibs/armeabi-v7a/yourfile.so`。

### 配置 `build.gradle` 文件
在 `app` 模塊的 `build.gradle` 文件中，確保包含以下配置

```gradle
android {
    ...
    sourceSets {
        main {
            jniLibs.srcDirs = ['src/main/jniLibs']
        }
    }
}
```

### 加載本地庫
確保在 `Java` 或 `Kotlin` 代碼中正確加載本地庫。例如
```Java
static {
    System.loadLibrary("yourfile");
}
```

### 使用本地方法
定義本地方法並調用它們。例如：
```Java
public class YourClass {
    public native void yourNativeMethod();
}
```
這樣，你就可以在 Android Studio 工程中使用已經編譯好的 .so 文件了。


## 在 `Android` 的 本地庫 C 代碼內調用集成進來的外部 `.so` 文件內的函數

### 確保外部 `.so` 文件已正確集成
確保外部 `.so` 文件已放置在 `jniLibs` 目錄中，並在 `build.gradle` 文件中配置正確。

### 在 `C/C++` 代碼中加載外部庫
使用 `dlopen` 函數動態加載外部庫。例如：
```c
#include <dlfcn.h>
void* handle = dlopen("libyourfile.so", RTLD_LAZY);
if (!handle) {
    // 處理加載錯誤
}
```

### 獲取函數指針
使用 `dlsym` 函數獲取外部庫中函數的指針。例如
```c
typedef void (*your_function_type)();
your_function_type your_function = (your_function_type) dlsym(handle, "your_function_name");
if (!your_function) {
    // 處理獲取函數指針錯誤
}
```

### 調用函數
使用獲取的函數指針調用外部庫中的函數。例如：
```c
your_function();
```

### 釋放庫
使用 `dlclose` 函數釋放動態加載的庫。例如：
```c
dlclose(handle);
```
這樣，你就可以在 `Android` 的 native 庫代碼內調用集成進來的外部 `.so` 文件內的函數了。
