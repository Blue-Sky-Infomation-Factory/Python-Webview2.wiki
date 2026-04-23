## Invoke Python APIs from JavaScript via Bridge

By configuring the bridge, we can expose specified functions from Python to be called from JavaScript. This tutorial will show you how to configure the bridge.

### Expose Python Methods

```python
from bsif_webview import WebViewApplication, WebViewVirtualHost

# Define the methods you want to expose
def example_function():
    return "check check!"

# Prepare a dictionary containing the methods you want to expose
api_object = {
    "method": example_function  # Expose example_function to JavaScript
}

# Create a WebViewApplication and pass the API object
app = WebViewApplication(
    virtual_hosts=[
        WebViewVirtualHost(
            src_path="C:\\webview",  # Path to the local resource folder
        )
    ],
    api=api_object  # Pass the API object
)

# Start the application and navigate to the local file
app.start(initial_uri="https://webview/index.html")
```

### Call Python Methods from JavaScript

index.html
```html
<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
</head>
<body>
    <h1>Hello from Python!</h1>
    <script>
        // Call Python method
        var result = webview.syncApi.method();
        console.log(result);  // Output: "check check!"
    </script>
</body>
</html>
```

> **Notes:**
> 
> - **API Object**:
> The API object can be a dictionary, module, or other object containing methods.
> If the API object is a non-dictionary object, webview will automatically expose public methods (methods not starting with an underscore) from the API object to JavaScript.
> - **Async Support**:
> Webview also supports Python async methods, allowing non-blocking calls from JavaScript. In JavaScript, use `webview.asyncApi.method()` to call methods asynchronously.

## Python Executing JavaScript Code

On the Python side, you can control webview to execute JavaScript code. To execute JavaScript code, use the `WebViewWindow.execute_javascript()` method.

```python
# Assuming `app` is an instance of WebViewApplication
# Get the main window
main_window = app.main_window

# Execute JavaScript code
main_window.execute_javascript("alert('Hello from Python!');")

# You can use callback functions to retrieve JavaScript execution results
def on_js_result(result):
    print(result)

main_window.execute_javascript("1 + 2", on_js_result)

# You can also use the async version to retrieve JavaScript execution results asynchronously
async def execute_js_async(js_code):
    result = await main_window.execute_javascript_await("1 + 2")
    print(result)
```

> **Notes:**
> 
> Your JavaScript code will execute in an isolated context, and variables declared in the code will not appear in the global scope.
> 
> If your JavaScript code encounters an error, the callback function and async result will only receive `None`. If you need to get error information, you need to catch exceptions in JavaScript and return error information.

## Bidirectional Message Channel

Through the bidirectional message channel, Python and JavaScript can asynchronously send and receive messages. The system will automatically convert messages to JSON format.

To send messages, use `WebViewWindow.post_message()` in Python to send messages, and use `webview.postMessage()` in JavaScript to send messages.
To receive messages, use `WebViewWindow.message_notifier.add_handler()` in Python to add message handlers, and use `webview.addEventListener("message", onMessage)` in JavaScript to receive messages.

### Sending and Receiving Messages on the Python Side
```python
# Assuming `app` is an instance of WebViewApplication
# Get the main window
main_window = app.main_window

# Send JSON-serializable messages from Python to JavaScript
main_window.post_message({"type": "greeting", "content": "Hello from Python!"})

# Define a message handler function to receive messages sent from JavaScript
def on_message(data):
    # `data` is automatically parsed JSON data
    print("Received message from JavaScript:", data)

# Register the message handler function
main_window.message_notifier.add_handler(on_message)
```

### Sending and Receiving Messages on the JavaScript Side
```js
// Send JSON-serializable messages from JavaScript to Python
webview.postMessage({ type: "greeting", content: "Hello from JavaScript!" });

// Listen for messages sent from Python
webview.addEventListener("message", function onMessage(event) {
    // `event.data` is automatically parsed JSON data
    console.log("Received message from Python:", event.data);
});
```

> **Notes:**
> 
> `webview.postMessage()` will automatically convert data to JSON before sending messages.
> 
> For sending `TypedArray` data (such as `Uint8Array`, `Float32Array`, etc.), webview adds a `toJSON` method for `TypedArray` on the JavaScript side, which will convert `TypedArray` to regular arrays.
