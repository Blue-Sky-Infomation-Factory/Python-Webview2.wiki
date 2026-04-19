## ⚠ Deprecated
This document is specifically for versions < 2.0.
The new version of this document is currently being written.

## Install package
Run following command in the terminal.
```powershell
pip install bsif_webview2
```
Or download the wheel from [release](https://github.com/Blue-Sky-Infomation-Factory/Python-Webview2/releases/latest), and then install it.
## Code example
```python
from webview import WebViewApplication

# Create an instance of WebViewApplication
app=WebViewApplication()

# Start the application and navigate to the specified URL
app.start("https://github.com/")
```
## Serve local source
```python
from webview import WebViewApplication, WebViewConfiguration

# Configuration for serving local files
configuration=WebViewConfiguration(
    vhost_path="C:\\webview", # path to your local source folder
)

# Create an instance of WebViewApplication with the specified configuration
app=WebViewApplication(configuration)

# Start the application and navigate to the local file
# "webview" is the default virtual host's name, the host's root is your source folder.
app.start("https://webview/index.html") # URL to your file
```