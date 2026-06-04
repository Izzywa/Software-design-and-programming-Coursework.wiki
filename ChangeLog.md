# 04062026

## `temple/build.gradle.kts`
Based on [Error Prone Documentation](https://errorprone.info/docs/installation), it requires a minimum JDK 21
```text
 Please note that Error Prone must be run on JDK 21 or newer. 
```

Hence the following change is made 
```kts
toolchain {
        languageVersion.set(JavaLanguageVersion.of(20)) --> 21
    }
```

Due to incompatibility with 
```kts
    id("net.ltgt.errorprone") version "latest.release"
```
and
```kts
    errorprone("com.google.errorprone:error_prone_core:latest.release")
```

Incompatible plugin error 
```bash
 Exception is:
org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':temple:compileJava' (registered by plugin class 'org.gradle.api.plugins.JavaBasePlugin').
```

fixed by changing the lombok version as per latest documentation by [io.freefair.lombok](https://plugins.gradle.org/plugin/io.freefair.lombok)

```kts
id("io.freefair.lombok") version "8.0.1" --> id("io.freefair.lombok") version "9.5.0"
 ```