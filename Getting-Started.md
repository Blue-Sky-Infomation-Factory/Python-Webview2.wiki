## 安装 Python 包

在终端运行以下命令
```powershell
pip install bsif_webview2
```

## 示例代码
```python
from bsif_webview import WebViewApplication

# 创建一个 WebViewApplication 的实例
app = WebViewApplication()

# 启动应用并导航到指定的 URL
app.start(initial_uri="https://github.com/")
```
## 从本地文件提供 Web 资源
```python
from bsif_webview import WebViewApplication, WebViewVirtualHost

# 用于提供本地文件资源的配置
v_host = WebViewVirtualHost(
    src_path="C:\\webview", # 本地资源文件夹的路径
)

# 创建一个 WebViewApplication 实例并配置虚拟主机
app = WebViewApplication(
    virtual_hosts=[v_host]
)

# 启动应用然后导航至本地文件
# "webview" 是虚拟主机默认的域名，主机根目录是你的资源文件夹
app.start(
    initial_uri="https://webview/index.html" # 文件的 URL
)
```