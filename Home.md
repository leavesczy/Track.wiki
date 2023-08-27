# 一、Trace

一个适用于 Android 的字节码插桩库

目前一共包含四个功能点：

- View Click 双击防抖。适用于 View 体系
- Compose Click 双击防抖。适用于 Jetpack Compose
- 替换 Class 的继承关系。可用于非侵入式地实现监控大图加载的功能
- 修复 Toast 在 Android 7.1 上的系统 bug。用于解决在 Android 7.1 系统上 Toast 由于 WindowToken 失效从而导致应用崩溃的问题

# 二、引入

在项目根目录下的 `build.gradle.kts` 或者 `build.gradle` 中引入插件

```kotlin
//kts
plugins {
    id("io.github.leavesczy.trace").version("latestVersion").apply(false)
}
```

```grovy
//grovy
plugins {
    id "io.github.leavesczy.trace" version "latestVersion" apply false
}
```

在项目主模块下的 `build.gradle.kts` 或者 `build.gradle` 中应用插件，需要哪些功能点就为其设置对应的参数即可

```kotlin
//kts
plugins {
    id("io.github.leavesczy.trace")
}

viewClickTrace {
    onClickClass = "x"
    onClickMethodName = "x"
    uncheckViewOnClickAnnotation = "x"
    include = setOf()
    exclude = setOf()
}

composeClickTrace {
    onClickClass = "x"
    onClickWhiteList = "x"
}

replaceClassTrace {
    originClass = "x"
    targetClass = "x"
    include = setOf()
    exclude = setOf()
}

toastTrace {
    toasterClass = "x"
    showToastMethodName = "x"
}
```

```grovy
//grovy
plugins {
    id("io.github.leavesczy.trace")
}

viewClickTrace {
    onClickClass = "x"
    onClickMethodName = "x"
    uncheckViewOnClickAnnotation = "x"
    include = []
    exclude = []
}

composeClickTrace {
    onClickClass = "x"
    onClickWhiteList = "x"
}

replaceClassTrace {
    originClass = "x"
    targetClass = "x"
    include = []
    exclude = []
}

toastTrace {
    toasterClass = "x"
    showToastMethodName = "x"
}
```

# 三、接入说明

- Trace 在 AGP 7.0+ 和 8.0+ 均已测试通过，更低版本的 AGP 则没有再特意进行验证
- Trace Plugin 也托管到了 GradlePluginPortal，可以在 [Trace](https://plugins.gradle.org/plugin/io.github.leavesczy.trace) 查看