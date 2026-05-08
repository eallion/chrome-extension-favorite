# Favorite Assistant - Chrome 扩展

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Web_Store-yellow?logo=google-chrome)](https://chromewebstore.google.com/detail/nepjakfedadjkpjpideoaobngonilmoi)
[![Version](https://img.shields.io/badge/version-1.0.1-blue.svg)](https://github.com/eallion/favorite)

Favorite 个人导航网站的 Chrome 浏览器扩展，支持快速保存书签到导航站。

## 功能

- **保存当前页面** — 一键保存当前浏览的页面到指定分类
- **自定义链接** — 手动输入标题、URL、说明
- **净化链接** — 去除 URL 中的追踪参数，保留干净链接
- **分类管理** — 支持顶级分类和二级目录
- **智能图标** — 支持 Favicon Extractor、Google API、自定义 API、自定义 URL 四种方式
- **配置持久化** — 记住域名、密码、上次使用的分类
- **分类缓存** — 5 分钟内不重复请求分类数据

## 安装

### 开发者模式

1. 下载 `chrome-extension-favorite-v1.0.1.zip` 并解压
2. 打开 Chrome → `chrome://extensions/`
3. 开启「开发者模式」
4. 点击「加载已解压的扩展程序」→ 选择解压后的文件夹

### Chrome 商店

[Chrome Web Store](https://chromewebstore.google.com/detail/nepjakfedadjkpjpideoaobngonilmoi)

## 配置

首次使用需要配置：

| 配置项 | 说明 | 示例 |
|--------|------|------|
| 导航域名 | Favorite 部署地址（不含协议） | `s.eallion.com` |
| 部署平台 | EdgeOne / Cloudflare | `EdgeOne` |
| 访问密码 | 环境变量 `PASSWORD` | `your-password` |

配置完成后点击「测试连接」验证，成功后自动跳转到保存页面。

## 使用

1. 浏览到要保存的网页
2. 点击扩展图标
3. （可选）点击「净化链接」去除追踪参数
4. 选择目标分类
5. 点击「保存」

## 权限

- `activeTab` — 获取当前标签页标题和 URL
- `storage` — 本地存储配置信息

## 隐私

- 不收集任何个人信息
- 所有配置存储在本地 `chrome.storage.sync`
- 仅与用户配置的导航站通信
