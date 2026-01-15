# RebirthRoll Website

投胎宝 RebirthRoll 的官方网站，包含应用介绍、隐私政策和用户协议。

## 页面结构

- `index.html` - 首页，应用介绍和功能展示
- `privacy.html` - 隐私政策
- `terms.html` - 用户协议（服务条款）
- `style.css` - 样式文件

## 功能特性

- 响应式设计，适配桌面和移动设备
- 支持中英文切换
- 现代化 UI 设计

## 部署到 GitHub Pages

### 首次部署设置

1. 将代码推送到 GitHub 仓库
2. 进入仓库设置 Settings → Pages
3. Source 选择 **"GitHub Actions"**
4. 推送代码后，GitHub Actions 会自动部署

### 部署配置

已配置 `.github/workflows/deploy.yml`，推送到 `main` 分支时会自动部署。

## 本地预览

可以使用任何静态文件服务器预览网站：

```bash
# 使用 Python
cd website
python3 -m http.server 8000

# 使用 Node.js (npx)
npx serve website

# 使用 PHP
cd website
php -S localhost:8000
```

然后在浏览器中访问 `http://localhost:8000`

## 访问链接

部署后可通过以下链接访问：

- 首页: https://jsyqrt.github.io/RebirthRoll-CS/
- 隐私政策: https://jsyqrt.github.io/RebirthRoll-CS/privacy.html
- 用户协议: https://jsyqrt.github.io/RebirthRoll-CS/terms.html

## 许可证

© 2026 投胎宝 RebirthRoll. All rights reserved.
