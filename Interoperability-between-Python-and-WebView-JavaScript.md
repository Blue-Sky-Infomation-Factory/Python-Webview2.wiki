## 在 JavaScript 通过 bridge 访问 Python 提供的 API

通过配置 bridge，我们可以暴露 Python 中指定的函数，以便从 JavaScript 调用他们。这段教程会向你展示如何配置 bridge。

### 暴露 Python 方法

```python
from bsif_webview import WebViewApplication, WebViewVirtualHost

# 定义你想暴露的方法
def example_function():
    return "check check!"

# 准备一个包含你想暴露的方法的字典
api_object = {
    "method": example_function  # 向 JavaScript 暴露 example_function
}

# 创建一个 WebViewApplication 并传入 API 对象
app = WebViewApplication(
    virtual_hosts=[
        WebViewVirtualHost(
            src_path="C:\\webview",  # 本地资源文件夹的路径
        )
    ],
    api=api_object  # 传入 API 对象
)

# 启动应用并导航至本地文件
app.start(initial_uri="https://webview/index.html")
```

### 在 JavaScript 中调用 Python 方法

index.html
```html
<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
</head>
<body>
    <h1>Hello from Python!</h1>
    <script>
        // 调用 Python 方法
        var result = webview.syncApi.method();
        console.log(result);  // 输出："check check!"
    </script>
</body>
</html>
```

> [!Note] 备注：
> 
> - **API 对象**：
> API 对象可以是字典、模块或其他包含方法的对象。
> 如果 API 对象是一个非字典的对象，webview 会自动将 API 对象中的公共方法（不以下划线开头的方法）暴露给 JavaScript。
> - **异步支持**：
> Webview 也支持 Python 异步方法，允许在 JavaScript 中非阻塞调用。在 JavaScript 中，使用 `webview.asyncApi.method()` 以异步方式调用方法。

## Python 执行 JavaScript 代码

在 Python 侧可以控制 webview 执行 JavaScript 代码。要执行 JavaScript 代码，使用 `WebViewWindow.execute_javascript()` 方法。

```python
# 假设 `app` 是 WebViewApplication 的实例
# 获得主窗口
main_window = app.main_window

# 执行 JavaScript 代码
main_window.execute_javascript("alert('Hello from Python!');")

# 你可以使用回调函数取回 JavaScript 的执行结果
def on_js_result(result):
    print(result)

main_window.execute_javascript("1 + 2", on_js_result)

# 你还可以使用异步版本，以异步方式取回 JavaScript 的执行结果
async def execute_js_async(js_code):
    result = await main_window.execute_javascript_await("1 + 2")
    print(result)
```

> [!Note] 备注：
> 
> 你的 JavaScript 代码会在一个独立的上下文中执行，代码中声明的变量不会出现在全局作用域中。
> 
> 如果你的 JavaScript 代码发生了错误，回调函数和异步结果只会获得 `None`。如果需要获取错误信息，你需要在 JavaScript 中捕获异常并返回错误信息。

## 双向消息通道

通过双向消息通道，Python 和 JavaScript 可以异步发送和接收消息。系统会自动将消息转换为 JSON 格式。

要发送消息，使用 `WebViewWindow.post_message()` 在 Python 中发送消息，使用 `webview.postMessage()` 在 JavaScript 中发送消息。
要接收消息，使用 `WebViewWindow.message_notifier.add_handler()` 在 Python 中添加消息处理函数，使用 `webview.addEventListener("message", onMessage)` 在 JavaScript 中接收消息。

### 在 Python 侧发送和接收消息
```python
# 假设 `app` 是 WebViewApplication 的实例
# 获得主窗口
main_window = app.main_window

# 从 Python 发送可 JSON 序列化的消息至 JavaScript

main_window.post_message({"type": "greeting", "content": "Hello from Python!"})

# 定义一个消息处理函数，用于接收 JavaScript 发送的消息
def on_message(data):
    # `data` 是自动解析后的 JSON 数据
    print("收到 JavaScript 发送的消息:", data)

# 注册消息处理函数
main_window.message_notifier.add_handler(on_message)
```

### 在 JavaScript 侧发送和接收消息
```js
// 从 JavaScript 发送可 JSON 序列化的消息至 Python
webview.postMessage({ type: "greeting", content: "Hello from JavaScript!" });

// 监听从 Python 发送的消息
webview.addEventListener("message", function onMessage(event) {
    // `event.data` 是自动解析后的 JSON 数据
    console.log("收到 Python 发送的消息:", event.data);
});
```

> [!Note] 备注：
> 
> `webview.postMessage()` 会在发送消息前自动将数据转换为 JSON 。
> 
> 为了发送 `TypedArray` 数据（例如 `Uint8Array`、 `Float32Array` 等），webview 在 JavaScript 侧为 `TypedArray` 添加了 `toJSON` 方法，该方法会将 `TypedArray` 转换为普通数组。