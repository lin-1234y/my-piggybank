# 项目 Agent 准则

本项目是 iPhone 个人收支记录工具。以后设计、修改、检查本项目时，必须优先遵守 iPhone 工具通用设计要求。

## 必读规则

- 通用规则文件：`C:\Users\Dad\Documents\Codex\2026-05-16\ashare-trading99\IPHONE_TOOL_GENERAL_REQUIREMENTS.md`
- 如果该文件可读取，开始设计或修改前应先阅读它。
- 如果该文件不可读取，应按下面的核心原则继续执行。

## 核心原则

- 优先为 iPhone 设计，不做电脑版缩小版。
- 打开后直接进入可用工具，不做宣传首页。
- 页面宽度贴合 iPhone，禁止横向滚动。
- 使用适合拇指点击的底部 Tab 导航，并避免遮挡内容。
- 表单、按钮、输入框要适合手指点击。
- 收支数据应保存在本地，支持离线使用。
- 应提供 JSON 导入和导出备份，必要时提供 CSV 导出。
- 总览页只展示最重要的数据，明细、筛选、设置优先放入弹窗或抽屉。
- 涉及每日记录时，优先使用日历视图。
- 图表必须服务于收支分析，不做无意义装饰。
- 弹窗要贴合 iPhone 宽度，标题和关闭按钮固定可见。
- 删除、导入、清空等危险操作必须有明确确认。
- 修改后应运行 JavaScript 语法检查。
- 重要布局修改后，应使用 iPhone 尺寸截图检查是否有横向滚动、遮挡、右侧空白或文字重叠。
- 用户没有明确说“上传”时，不要上传 GitHub。

## 推荐项目文件

- `index.html`：主工具页面。
- `manifest.webmanifest`：iPhone 主屏幕 App 配置。
- `service-worker.js`：离线缓存。
- `icon-512.png`：主图标。
- `apple-touch-icon.png`：iPhone 主屏幕图标。
- `README.md`：工具说明。
- `IPHONE_TOOL_GENERAL_REQUIREMENTS.md`：通用 iPhone 工具要求。

