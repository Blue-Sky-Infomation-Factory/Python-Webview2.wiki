## ⚠ Deprecated
This document is specifically for versions < 2.0.
The new version of this document is currently being written.

This package provide 2 ways for communication between Python and WebView JavaScript.

## Invoking Python API from JavaScript with a Bridge
To set up the bridge, we'll need to expose the desired Python functions so that they can be called from JavaScript.
This guide will show you how to set up and configure the API.

### Exposing Python Methods
In Python, we first define the methods we want to expose and configure them within a `WebViewConfiguration` object.
```python
from webview import WebViewApplication, WebViewConfiguration

# Define the function you want to expose
def example_function():
    return "check check!"

# Prepare your API object by defining methods you want to expose
api_object = {
    "method": example_function  # Expose example_function to JavaScript
}

# Set up the configuration, specifying your local file path and API object
configuration = WebViewConfiguration(
    vhost_path="C:\\webview",  # path to your local source folder for WebView
    api=api_object  # Pass the API object to the configuration
)

# Create a WebView application with the specified configuration
app = WebViewApplication(configuration)

# Start the application and load your HTML file
app.start("https://webview/index.html")
```

> **Notes:**
> - **API Object Flexibility**:
> The API object can be a dictionary, module, or any other object containing methods.
> The package will automatically pick up the public methods (methods that do not start with an underscore).
> - **Asynchronous Support**: The package also supports asynchronous methods in Python,
> allowing for non-blocking calls if needed.

### Calling Python from JavaScript
Once the WebView application is running, the functions defined in your API object become available in JavaScript.
You can call these functions as follows:

```js
var result = webview.syncApi.method();
console.log(result);  // Output: "check check!"
```

> **Notes:**
> - **Asynchronous Calls**: In JavaScript, asynchronous calls would use `webview.asyncApi.method()` instead of `syncApi`.

## Bidirectional message channel
With bidirectional messaging, Python and JavaScript can send and receive messages asynchronously,
using JSON-formatted data automatically handled by the system.
This functionality is ideal for real-time updates, event notifications, and other forms of asynchronous communication.

To send a message, use `WebViewApplication.post_message()` in Python and `webview.postMessage()` in JavaScript.
To receive messages, use `WebViewApplication.message_handlers.add_handler()` in Python
and `webview.addMessageListener()` in JavaScript.

### Sending and Receiving Messages in Python
```python
# Assuming `app` is an instance of WebViewApplication

# Send a JSON-serializable message from Python to JavaScript
app.post_message({"type": "greeting", "content": "Hello from Python!"})

# Define a handler for messages received from JavaScript
def on_message(data):
    # `data` is automatically parsed JSON
    print("Received message from JavaScript:", data)

# Register the message handler
app.message_handlers.add_handler(on_message)
```

### Sending and Receiving Messages in JavaScript:
```js
// Send a JSON-serializable message from JavaScript to Python
webview.postMessage({ type: "greeting", content: "Hello from JavaScript!" });

// Set up a listener for messages from Python
webview.addMessageListener(function(event) {
    // `event.data` is automatically parsed JSON
    console.log("Received message from Python:", event.data);
});
```

> **Notes:**
>
> `webview.postMessage()` automatically JSON-stringifies the data before sending it to Python.
> If `TypedArray` data (e.g., `Uint8Array`, `Float32Array`) is included, WebView will convert it to a regular array.