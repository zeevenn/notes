---
title: 异常处理
date: 2026-08-05
category: java
---

## 异常对象与传播

读取端口配置时，文件可能不存在，内容也可能无法转换成整数。Java 用异常对象报告这类失败：类型区分问题，消息描述原因，调用栈记录调用位置。

```java
public class StartupDemo {
    public static void main(String[] args) {
        start("abc");
        System.out.println("启动完成");
    }

    static void start(String text) {
        int port = Integer.parseInt(text);
        System.out.println("启动端口：" + port);
    }
}
```

调用方向是 `main → start → Integer.parseInt`。转换失败后，异常沿调用链向外传播；`start()` 和 `main()` 都没有捕获它，主线程结束，“启动端口”和“启动完成”均不会输出。

调用栈省略 JDK 内部调用帧后：

```text
Exception in thread "main" java.lang.NumberFormatException: For input string: "abc"
    ...
    at StartupDemo.start(StartupDemo.java:8)
    at StartupDemo.main(StartupDemo.java:3)
```

调用栈从失败位置向调用方展开，行号对应源码位置。

## 异常类型与处理要求

### Throwable、Error 与 Exception

能够被抛出的对象都属于 `Throwable` 或其子类。`Error` 通常表示普通业务代码不应尝试恢复的严重问题；`Exception` 表示应用可能需要处理的失败。

```text
Throwable
├── Error
│   └── VirtualMachineError
│       ├── OutOfMemoryError
│       └── StackOverflowError
└── Exception
    ├── RuntimeException
    │   ├── NullPointerException
    │   ├── IndexOutOfBoundsException
    │   └── IllegalArgumentException
    │       └── NumberFormatException
    └── IOException
        └── FileSystemException
            └── NoSuchFileException
```

### 受检异常与非受检异常

`RuntimeException`、`Error` 及其子类属于**非受检异常**（unchecked exception），编译器不强制要求捕获或声明。例如 `Integer.parseInt("abc")` 即使没有异常处理也能通过编译，运行时仍会抛出 `NumberFormatException`。

其余 `Throwable` 类型属于**受检异常**（checked exception），常见的有 `IOException`。可能抛出受检异常的代码必须满足以下条件之一，否则编译失败：

- 用 `try-catch` 捕获异常。
- 在所在方法的 `throws` 子句中声明异常，让调用方处理。

受检与非受检描述的是编译期要求，异常本身都在运行时发生。

## 捕获与处理异常

### try-catch

```java
String input = "abc";
try {
    int port = Integer.parseInt(input);
    System.out.println("端口：" + port);
} catch (NumberFormatException e) {
    System.out.println("端口必须是整数");
}
System.out.println("解析结束");
```

输出：

```text
端口必须是整数
解析结束
```

异常发生后，`try` 中剩余语句被跳过，控制权交给匹配的 `catch`。`catch` 正常结束后继续执行后续代码，不会回到出错位置重试。

`e` 是捕获到的异常对象。`e.getMessage()` 返回错误消息，`e.printStackTrace()` 输出异常类型、消息和调用栈。

### 多个 catch 与合并捕获

`catch` 匹配指定类型及其子类型。需要区分不同失败时，按从具体到一般的顺序捕获：

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;

try {
    System.out.println(Files.readString(Path.of("port.txt")));
} catch (NoSuchFileException e) {
    System.out.println("请先创建 port.txt");
} catch (IOException e) {
    System.out.println("读取配置失败：" + e.getMessage());
}
```

Java 从上到下选择第一个匹配的 `catch`。若将 `IOException` 放在前面，后面的 `NoSuchFileException` 分支会被覆盖，导致编译错误。

多个异常采用相同处理方式时，可以用 `|` 合并捕获：

```java
try {
    String text = Files.readString(Path.of("port.txt"));
    int port = Integer.parseInt(text.trim());
    System.out.println("端口：" + port);
} catch (IOException | NumberFormatException e) {
    System.out.println("请检查配置文件及端口格式：" + e.getMessage());
}
```

合并的异常类型不能存在父子关系。`IOException | NoSuchFileException` 无法通过编译，因为前者已经包含后者。

### finally

`finally` 在离开 `try` 结构前执行，即使 `try` 中执行了 `return`，或异常没有被当前 `catch` 捕获。

```java
static int result() {
    try {
        return 1;
    } finally {
        System.out.println("执行清理");
    }
}
```

`System.out.println(result())` 输出：

```text
执行清理
1
```

在 `finally` 中执行 `return` 或抛出异常，会覆盖原本准备返回的结果或继续传播的异常：

```java
static int result() {
    try {
        return 1;
    } finally {
        return 2;
    }
}
```

`result()` 返回 `2`。清理代码应避免改变原有的返回结果或异常。程序被强制终止或虚拟机退出时，不能保证 `finally` 执行。

### try-with-resources

文件读取器需要在使用后关闭。try-with-resources 在正常结束或异常退出时，自动关闭资源列表中已成功初始化的非空资源。

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

static String readFirstLine(String file) throws IOException {
    try (BufferedReader reader = Files.newBufferedReader(Path.of(file))) {
        return reader.readLine();
    }
}
```

#### AutoCloseable 接口与实现

资源类型必须实现 `java.lang.AutoCloseable`，其接口声明为：

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

退出 `try` 块时自动调用资源的 `close()`。实现类可以缩小或省略 `throws` 声明；关闭失败时也可以抛出异常：

```java
class Resource implements AutoCloseable {
    private final String name;

    Resource(String name) {
        this.name = name;
    }

    @Override
    public void close() throws IOException {
        System.out.println("关闭：" + name);
        throw new IOException("关闭失败：" + name);
    }
}
```

#### 关闭顺序与 suppressed 异常

多个资源用分号分隔，按声明的相反顺序关闭；一个资源关闭失败，不会阻止其他资源关闭。

操作和关闭同时失败时，操作异常作为主异常传播，关闭异常作为**被抑制异常**（suppressed exception）保存在主异常的 `getSuppressed()` 中。

```java
try (Resource first = new Resource("first");
     Resource second = new Resource("second")) {
    throw new IOException("操作失败");
} catch (IOException e) {
    System.out.println("主异常：" + e.getMessage());
    for (Throwable suppressed : e.getSuppressed()) {
        System.out.println("被抑制异常：" + suppressed.getMessage());
    }
}
```

输出：

```text
关闭：second
关闭：first
主异常：操作失败
被抑制异常：关闭失败：second
被抑制异常：关闭失败：first
```

`try` 块正常结束而关闭失败时，第一个关闭异常作为主异常传播，其余关闭异常被抑制。后续资源初始化失败时，之前已初始化的资源也会关闭。

#### 复用已有资源变量

```java
BufferedReader reader = Files.newBufferedReader(Path.of("port.txt"));
try (reader) {
    System.out.println(reader.readLine());
}
```

已有变量必须是 `final`，或满足事实上的 `final`：初始化后没有再次赋值。

## 使用 throws 声明异常

`throws` 声明方法可能向外传播的异常，不会主动抛出异常。

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class ConfigDemo {
    public static void main(String[] args) {
        try {
            String text = readConfig("port.txt");
            System.out.println("配置内容：" + text);
        } catch (IOException e) {
            System.out.println("无法读取配置：" + e.getMessage());
        }
    }

    static String readConfig(String file) throws IOException {
        return Files.readString(Path.of(file));
    }
}
```

`Files.readString()` 可能抛出 `IOException`，`readConfig()` 通过 `throws IOException` 向调用方声明，`main()` 再捕获处理。非受检异常也可以写在 `throws` 中，但编译器不强制要求。

`main()` 也可以声明 `throws IOException`；异常若一直未被捕获，主线程会结束并报告异常。

## 抛出与包装异常

### throw

端口配置只接受 1～65535，超出范围时用 `throw` 抛出异常：

```java
static int parsePort(String text) {
    int port = Integer.parseInt(text);
    if (port < 1 || port > 65535) {
        throw new IllegalArgumentException("端口超出范围：" + port);
    }
    return port;
}
```

`parsePort("8080")` 返回 `8080`，`parsePort("70000")` 抛出 `IllegalArgumentException`。

`throw` 将控制权交给匹配的 `catch`；当前方法没有捕获时，异常继续向调用方传播。

### 自定义异常

用独立的异常类型表示“配置加载失败”：

```java
class ConfigException extends RuntimeException {
    ConfigException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 保留 cause 与调用栈输出

文件读取或端口解析失败时，包装成 `ConfigException`，并把原始异常传入构造方法：

```java
static int loadPort(String file) {
    try {
        return parsePort(readConfig(file).trim());
    } catch (IOException | IllegalArgumentException e) {
        throw new ConfigException("无法加载端口配置：" + file, e);
    }
}
```

第二个参数 `e` 是新异常的原始原因（cause），可以通过 `getCause()` 取得。`port.txt` 内容为 `abc` 时，异常调用栈包含以下信息：

```text
ConfigException: 无法加载端口配置：port.txt
    ...
Caused by: java.lang.NumberFormatException: For input string: "abc"
    ...
```

外层异常说明失败的操作，`Caused by:` 保留底层失败的类型、消息和调用位置。只复制 `e.getMessage()` 不会建立异常因果链。
