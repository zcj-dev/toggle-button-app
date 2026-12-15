# 一键到开关 - 微信可用 H5 部署包

[![GitHub release](https://img.shields.io/github/v/release/zcj-dev/toggle-button-app)](https://github.com/zcj-dev/toggle-button-app/releases)
[![CI](https://github.com/zcj-dev/toggle-button-app/actions/workflows/ci.yml/badge.svg)](https://github.com/zcj-dev/toggle-button-app/actions/workflows/ci.yml)
[![Secret Scan](https://github.com/zcj-dev/toggle-button-app/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/zcj-dev/toggle-button-app/actions/workflows/secret-scan.yml)
![single file](https://img.shields.io/badge/single%20file-3KB-6E56CF)
![build](https://img.shields.io/badge/build-none-brightgreen)
![license](https://img.shields.io/badge/license-MIT-green)

**在线演示**：https://zcj-dev.github.io/toggle-button-app/

## 📦 文件夹结构
```
toggle-button-app/
├── index.html      # 核心页面（单文件，无构建）
├── netlify.toml    # Netlify 部署配置
└── vercel.json     # Vercel 部署配置
```

## 🚀 30 秒部署（任选其一）

### 方案 A：Netlify（推荐，国内访问较快）
1. 打开 https://app.netlify.com/drop
2. 把 **整个 `toggle-button-app` 文件夹拖进去**
3. 等 10 秒 → 得到 `https://xxx.netlify.app` 永久链接

### 方案 B：Vercel（全球 CDN 快）
1. 打开 https://vercel.com/new
2. 点击 "Browse" 选择 `toggle-button-app` 文件夹
3. 点击 Deploy → 得到 `https://xxx.vercel.app`

### 方案 C：GitHub Pages（自己托管）
1. 新建 GitHub 仓库 → 上传这三个文件
2. Settings → Pages → Source: Deploy from branch → main
4. 等 1 分钟 → `https://你的用户名.github.io/仓库名/`

## 📱 微信里怎么用
- 把链接发给好友/群/朋友圈
- 微信内置浏览器直接打开，**点按钮即用**
- 长按页面 →「收藏」或「转发」
- iOS Safari/安卓 Chrome →「添加到主屏幕」→ 像原生 App 一样有图标

## ✨ 功能确认
- ✅ 点一下 → 绿色滑动、显示「到了」（脉冲动画）
- ✅ 再点一下 → 灰色滑回、「到了」消失
- ✅ 深色模式自动跟随系统
- ✅ 横竖屏自适应、安全区适配
- ✅ 无障碍：键盘 Enter/空格、aria 属性
- ✅ 单文件 3KB、无构建、CDN 全球秒开

## 🛠 想改文案/颜色？
直接用记事本打开 `index.html` 改：
- 搜「到了」→ 改成你想要的字
- 搜 `green-500` `green-100` `green-800` → 改成 `blue-500` `red-500` 等
- 搜 `w-28 h-16` → 改按钮大小

---

**一键部署**：把本仓库拖到 netlify.app 或 vercel.com → 发链接给微信 → 完事。
（页面为单文件 `index.html`，无构建步骤，改动后直接重新部署即可。）
