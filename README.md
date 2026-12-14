# imas-versions

公开版本参数静态 JSON 接口，不包含任何资产文件或凭据。

## 可调用接口

基础地址：`https://patchouliwxy.github.io/imas-versions`

- `/gkmas`（或 `/gkmas.json`）
- `/scsp`（或 `/scsp.json`）
- `/mltd`（或 `/mltd.json`）
- `/cgss`（或 `/cgss.json`）
- `/versions.json`

## 调用方法

直接通过 HTTP `GET` 请求对应接口即可获取 JSON：

```python
import json, urllib.request

with urllib.request.urlopen("https://patchouliwxy.github.io/imas-versions/scsp", timeout=15) as r:
    data = json.loads(r.read().decode("utf-8"))
```

```sh
curl -s https://patchouliwxy.github.io/imas-versions/scsp
```
