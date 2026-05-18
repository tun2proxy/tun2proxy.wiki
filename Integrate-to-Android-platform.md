# how to integrate `tun2proxy` into Android project

> [!NOTE]
> For a version upgrade, the function declarations shown in this tutorial are no longer applicable.

## create a new Android project with native code support

![image](https://github.com/user-attachments/assets/e7d97775-c0b7-4e25-a266-bdc3a77e4a2c)

![image](https://github.com/user-attachments/assets/ab3691f3-f182-4074-9637-58e2d6427237)

![image](https://github.com/user-attachments/assets/fa8e9e8e-0691-4f6e-8ec8-8e2fa567c8f3)

![image](https://github.com/user-attachments/assets/1dc0025d-7570-4e9b-84d9-d4e781458ee5)

![image](https://github.com/user-attachments/assets/c0658d56-4147-4425-85bd-0f519336699f)

## create a native function in the project

- open the `MainActivity.java` file and add a native function `startTun2proxy`

  ```java
  package com.mygroup.myapp;

  public class MainActivity extends AppCompatActivity {
      // ...
      static public native int startTun2proxy(String proxyUrl, int tunFd,
          boolean close_fd_on_drop, char tunMtu, int dns_strategy,
          int verbosity);
  }
  ```
- then click the `startTun2proxy` function and press `Alt+Shift+Enter` to create the native function in the `C` file.

  ![image](https://github.com/user-attachments/assets/d3d1b957-bf61-4635-85d4-a0498b46f657)

- Now open the `native-lib.cpp` file and you will see the generated `startTun2proxy` function.
  ```cpp
  // ...
  extern "C" JNIEXPORT jint JNICALL
  Java_com_mygroup_myapp_MainActivity_startTun2proxy(
          JNIEnv *env, jclass clazz, jstring proxy_url,
          jint tun_fd, jboolean close_fd_on_drop,
          jchar tun_mtu, jint dns_strategy,
          jint verbosity) {
      // TODO: implement startTun2proxy()
  }
  ```

## put the `tun2proxy` binary into the project

- [Download the `tun2proxy` android binary](https://github.com/tun2proxy/tun2proxy/releases/latest/download/tun2proxy-android-libs.zip)

- create `jniLibs` directory in the `app` directory

- extract the `tun2proxy` binary and put the `.so` files into the `./app/jniLibs` directory
  ```plaintext
  myapp
  |
  +---app
  |   |
  |   +---jniLibs
  |   |   |
  |   |   +---arm64-v8a
  |   |   |       libtun2proxy.so
  |   |   |
  |   |   +---armeabi-v7a
  |   |   |       libtun2proxy.so
  |   |   |
  |   |   +---x86
  |   |   |       libtun2proxy.so
  |   |   |
  |   |   \---x86_64
  |   |           libtun2proxy.so
  ```
- configure the `build.gradle` file of the `app` module, the path is `./app/build.gradle`
  ```gradle
  android {
      ...
      sourceSets {
          main {
              jniLibs.srcDirs = ['jniLibs']
          }
      }
  }
  ```

  ![image](https://github.com/user-attachments/assets/3e36005b-7382-4ce0-ac64-a4285c8d108b)

## integrate `tun2proxy` into the cpp stub library

- put the `tun2proxy.h` file into the `app/src/main/cpp/` directory, and include it in the `native-lib.cpp` file
  ```cpp
  #include "tun2proxy.h"
  ```

- add function pointer definition `pfn_tun2proxy_with_fd_run` for the declaration of `tun2proxy_with_fd_run` in the `tun2proxy.h` file
  ```cpp
  // ...
  int tun2proxy_with_fd_run(const char *proxy_url,
      // ...
  );
  typedef int (*pfn_tun2proxy_with_fd_run)(const char *proxy_url,
      // ...
  );
  ```

- load the `tun2proxy` library in the `Java_com_mygroup_myapp_MainActivity_startTun2proxy` function
  and call the `tun2proxy_with_fd_run` function
  ```cpp
  static void* t2p_handle = NULL;

  extern "C" JNIEXPORT jint JNICALL
  Java_com_mygroup_myapp_MainActivity_startTun2proxy(
          JNIEnv *env, jclass clazz,
          jstring proxy_url,
          jint tun_fd, jboolean close_fd_on_drop,
          jchar tun_mtu, jint dns_strategy,
          jint verbosity) {
      if (t2p_handle) {
          return -3;
      }

      // load the tun2proxy library
      t2p_handle = dlopen("libtun2proxy.so", RTLD_LAZY);
      if (!t2p_handle) {
          return -1;
      }

      // get the tun2proxy_with_fd_run function pointer
      pfn_tun2proxy_with_fd_run t2p_run = (pfn_tun2proxy_with_fd_run) dlsym(t2p_handle, "tun2proxy_with_fd_run");
      if (!t2p_run) {
          return -2;
      }

      // call the tun2proxy_with_fd_run function
      const char *nativeString = env->GetStringUTFChars(proxy_url, NULL);
      int r = t2p_run(nativeString, tun_fd, close_fd_on_drop, false, tun_mtu,
                      (Tun2proxyDns)dns_strategy, (Tun2proxyVerbosity)verbosity);
      env->ReleaseStringUTFChars(proxy_url, nativeString);

      // dlclose(t2p_handle);
      t2p_handle = NULL;

      return r;
  }
  ```

## execute `tun2proxy` from Java code

- open the `MainActivity.java` file and create a single thread to execute the `startTun2proxy` function
  ```java
  public class MainActivity extends AppCompatActivity {
      // ...
      private Thread tun2proxyThread;

      // this code just for demonstration, you should implement with VpnService framework
      private void startTun2proxyInBackground() {
          if (tun2proxyThread == null || !tun2proxyThread.isAlive()) {
              tun2proxyThread = new Thread(new Runnable() {
                  @Override
                  public void run() {
                      // Set your proxy server here
                      String proxyUrl = "socks5://127.0.0.1:1080";
                      int tunFd = 3;
                      int verbosity = 3; // info level
                      int dns_strategy = 2; // direct DNS query
                      MainActivity.startTun2proxy(proxyUrl, tunFd, false, (char) 1500, dns_strategy, verbosity);
                  }
              });
              tun2proxyThread.start();
          }
      }
  }
  ```

## build the project and run it on your android device

## check the .apk file to see if the `tun2proxy` library is included

![image](https://github.com/user-attachments/assets/ce22eb98-4eee-4305-9f30-e3040e88fcb8)

> [tun2proxy-android-demo.zip](https://github.com/user-attachments/files/18211784/tun2proxy-android-demo.zip)
