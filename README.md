# 粒子文字特效（Canvas）

打开 `index.html` 即可看到粒子文字效果（鼠标靠近会把粒子推开，移开会回到原位）。

## 本地运行（推荐）

有些浏览器对 `file://` 下的资源/权限限制更严格，建议用本地静态服务器打开：

```bash
python3 -m http.server 5173
```

然后访问 `http://localhost:5173/`。

## 修改文字/密度

在 `index.html` 里改 `config`：

- `text`: 显示文字
- `fontSize`: 字体大小
- `particleSpacing`: 粒子密度（越小越密）
- `returnSpeed`: 回弹速度

