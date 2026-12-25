[English](../README.md) | [Русский](README.ru.md) | [Español](README.es.md) | **中文** | [Deutsch](README.de.md)

# SubPass

**Apple Wallet 风格的订阅与余额续航追踪器——100% 本地运行，零后端**

> 清楚余额还够扣几次款，以及什么时候该充值。

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.16-06B6D4?logo=tailwindcss&logoColor=white)
![htm](https://img.shields.io/badge/htm-3.1.1-673AB8)
![Lucide](https://img.shields.io/badge/Lucide-0.469.0-F56565)
![Build](https://img.shields.io/badge/build-none-brightgreen)
![Data](https://img.shields.io/badge/data-100%25_local-blue)

一款单页网页应用，适合用预付余额（例如 Apple ID）支付订阅的人。无需服务器、无需注册、无需构建。

## 功能

- **掌控 Apple ID 余额。** 查看余额还能用多久、哪一笔扣款会最先失败、还差多少钱。
- **多个钱包。** Apple ID、Google Play、银行卡、PayPal、现金等，每个钱包单独预测。删除钱包时，其订阅会转到另一个钱包（优先相同货币），并可撤销；唯一的钱包无法删除。展开卡片后，下方有“充值和编辑”和“删除钱包”按钮。默认名称（现金、银行卡等）随界面语言切换，您自己输入的名称保持不变。
- **“如果充值”滑块。** 充值之前先试算金额。
- **订阅管理。** 支持 30 天、365 天和试用周期；“已扣款”和“跳过”按钮均可撤销。
- **支出分析。** 查看每月、每年支出，以及未来 30 天需要准备的金额。
- **日历提醒。** 选择要提醒的订阅，导出 `.ics` 文件到 Apple 或 Google 日历。
- **热门服务快捷填写。** SoundCloud Go+、Apple TV+、Xbox Game Pass、PlayStation Plus、Discord Nitro、Microsoft 365 等会自动填入大致的美国价格和扣款周期。
- **主屏幕图标。** 将页面添加到 iOS 或 Android 主屏幕，像应用一样打开。再次点按“钱包”标签即可回到卡片叠放视图。
- **三种货币。** 支持 €、$ 和 ₽，汇率由您自行设置；换算后的金额标注“≈”。
- **五种语言。** 英语、俄语、西班牙语、简体中文和德语，按浏览器语言自动识别。
- **浅色与深色主题**，移动端优先，最窄支持 320 px。

## 隐私

- 数据只保存在浏览器的 `localStorage` 中，没有服务器，也没有统计分析。
- 内容安全策略（`connect-src 'none'`）禁止页面发起携带您数据的网络请求。
- 仅在从 CDN（unpkg.com 和 cdn.tailwindcss.com）加载程序库时需要联网。
- 应用不会连接 Apple 或任何支付服务，余额需要您手动填写。
- 清除网站数据会删除全部内容，请不时在设置中导出 JSON 备份。

## 快速开始

下载或克隆本仓库，用现代浏览器打开 `index.html` 即可。

也可以启动本地服务器：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

然后打开 <http://localhost:8000>。

想先体验一下，可在空白的钱包页面点击 **加载演示数据**。

## 项目结构

| | |
|---|---|
| `index.html` | 整个应用 |
| `CLAUDE.md` | 代码开发规则（俄语） |
| `docs/` | 翻译版文档 |
