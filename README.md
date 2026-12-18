# 个人投资记录本

轻量、零依赖的个人投资记录工具。当前版本仅使用浏览器本地缓存保存数据，适合部署到 GitHub Pages，并可在 iPhone Safari 中添加到主屏幕。

## 功能

- 多账户、多币种、投资目的分类
- 持仓、买入、卖出、股息分红流水
- 摊薄成本、已实现盈亏、税后股息统计
- 手动填写参考现价与未实现收益
- JSON 导入 / 导出备份
- 手机端响应式布局
- PWA 清单、图标与离线缓存

## 本地运行

直接用浏览器打开 `index.html` 即可。

也可以在项目目录启动静态服务器：

```bash
python3 -m http.server 8000
```

然后访问：

```text
http://localhost:8000
```

## 部署到 GitHub Pages

1. 将本目录文件推送到 GitHub 仓库。
2. 打开仓库的 **Settings → Pages**。
3. **Source** 选择 `Deploy from a branch`。
4. **Branch** 选择 `main`，目录选择 `/ (root)`。
5. 保存后等待 GitHub Pages 发布。

访问地址通常为：

```text
https://<用户名>.github.io/<仓库名>/
```

## 在 iPhone 上安装

1. 使用 Safari 打开 GitHub Pages 地址。
2. 点击底部“分享”按钮。
3. 选择“添加到主屏幕”。
4. 点击“添加”。

## 数据保存说明

数据保存在当前浏览器的 `localStorage` 中：

- 不同浏览器之间不共享
- 清除网站数据会丢失
- 卸载主屏幕应用可能影响本地数据
- 更换设备前，请使用右上角“导出 JSON”备份
- 导入 JSON 可恢复此前备份

## 文件说明

```text
index.html              应用主页面
manifest.webmanifest    PWA 清单
sw.js                   离线缓存 Service Worker
icons/                  应用图标
.gitignore              忽略本地数据和系统文件
```

旧版 `server.ps1` 与 `start.bat` 仅用于本地写入 `portfolio-data.json`，当前浏览器缓存版本不再依赖它们。
