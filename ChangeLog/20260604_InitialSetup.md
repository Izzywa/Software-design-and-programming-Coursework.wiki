# `temple/build.gradle.kts`
---
Author: Najwa
___


## Error Prone incompatibility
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

## Incompatible plugin error 
```bash
 Exception is:
org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':temple:compileJava' (registered by plugin class 'org.gradle.api.plugins.JavaBasePlugin').
```

fixed by changing the lombok version as per latest documentation by [io.freefair.lombok](https://plugins.gradle.org/plugin/io.freefair.lombok)

```kts
id("io.freefair.lombok") version "8.0.1" --> id("io.freefair.lombok") version "9.5.0"
 ```

## Google guava vulnerability
Google guava dependency updated following dependency warning

```kts
implementation("com.google.guava:guava:31.1-jre") --> implementation("com.google.guava:guava:32.0.1-android")
```

```text
Dependency maven:com.google.guava:guava:31.1-jre is vulnerable

Update to unaffected version 32.0.1-android

CVE-2023-2976,  Score: 5.5

Use of Java's default temporary directory for file creation in "FileBackedOutputStream" in Google Guava versions 1.0 to 31.1 on Unix systems and Android Ice Cream Sandwich allows other users and apps on the machine with access to the default Java temporary directory to be able to access the files created by the class.
Even though the security vulnerability is fixed in version 32.0.0, we recommend using version 32.0.1 as version 32.0.0 breaks some functionality under Windows. Even though the security vulnerability is fixed in version 32.0.0, maintainers recommend using version 32.0.1 as version 32.0.0 breaks some functionality under Windows.

Read More: https://www.mend.io/vulnerability-database/CVE-2023-2976?utm_source=JetBrains

CVE-2020-8908,  Score: 3.3

A temp directory creation vulnerability exists in Guava prior to version 32.0.0 allowing an attacker with access to the machine to potentially access data in a temporary directory created by the Guava com.google.common.io.Files.createTempDir(). The permissions granted to the directory created default to the standard unix-like /tmp ones, leaving the files open. Maintainers recommend explicitly changing the permissions after the creation of the directory, or removing uses of the vulnerable method.
 Mend Note: The description of this vulnerability differs from MITRE.

Read More: https://www.mend.io/vulnerability-database/CVE-2020-8908?utm_source=JetBrains

Results powered by Mend.io
```