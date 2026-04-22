## Install Python Package

Run the following command in the terminal:
```powershell
pip install bsif_webview2
```

## Example Code
```python
from bsif_webview import WebViewApplication

# Create an instance of WebViewApplication
app = WebViewApplication()

# Start the application and navigate to the specified URL
app.start(initial_uri="https://github.com/")
```

## Serving Web Resources from Local Files
```python
from bsif_webview import WebViewApplication, WebViewVirtualHost

# Configuration for serving local file resources
v_host = WebViewVirtualHost(
    src_path="C:\\webview", # Path to the local resource folder
)

# Create a WebViewApplication instance and configure the virtual host
app = WebViewApplication(
    virtual_hosts=[v_host]
)

# Start the application and navigate to the local file
# "webview" is the default domain for the virtual host, the root directory is your resource folder
app.start(
    initial_uri="https://webview/index.html" # URL of the file
)
```
