# Antigravity 简体中文界面 + 繁体中文按钮（油猴脚本）

将 Google Antigravity 网页端 / 远程控制 / 本地 Web IDE 的界面正文汉化为**简体中文**，并将所有按钮自动设定为**繁体中文**（离线词库，零外部依赖）。

## 一键安装

在已安装脚本管理器（桌面端 **Tampermonkey / Violentmonkey**，iOS Safari **Stay / Userscripts**，Android **Firefox / Edge + Tampermonkey**）的浏览器中直接点击下方链接：

👉 **[点击一键安装 `antigravity-zh-cn-tw-buttons.user.js`](https://raw.githubusercontent.com/xuanrwee0125/antigravity-zh-cn-tw-buttons/main/antigravity-zh-cn-tw-buttons.user.js)**

或复制直链到脚本管理器的「从 URL 安装」：

```text
https://raw.githubusercontent.com/xuanrwee0125/antigravity-zh-cn-tw-buttons/main/antigravity-zh-cn-tw-buttons.user.js
```

## 特性

- **界面简体中文**：内置 5,895 条 Antigravity 精选 UI 词库与动态短语规则，保持 Monaco 代码编辑器、代码块、AI 回复 Markdown 正文及用户输入区原样不受影响。
- **所有按钮繁体中文**：自动识别 `<button>`、`[role="button"]`、`<input type="button|submit|reset">`、`.monaco-button`、`.action-label` 及按钮 `title` / `aria-label`，使用内置 OpenCC (`STCharacters` + `STPhrases` + `TWVariants`) 精准转为标准繁体中文。
- **移动端与桌面端通用**：零外部网络请求，在手机浏览器与电脑浏览器中均可独立离线运行。

## 致谢与协议

- 界面简体中文词库与 React Fiber 安全 DOM 翻译引擎基于 [antigravity-cn-community/Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization)（MIT License）。
- 简繁转换词表基于 [BYVoid/OpenCC](https://github.com/BYVoid/OpenCC)（Apache-2.0 License）。
