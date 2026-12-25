# Clash Verge Rev 2.5.x 半透明玻璃主题 CSS

适配 **Clash Verge Rev v2.5.x**（`@scope` 注入机制 + TanStack 虚拟列表新版 DOM）的全局半透明玻璃态主题，支持浅色 / 深色模式自动切换。

## 使用方法

1. 打开 Clash Verge Rev → **设置** → **主题设置** → **CSS 注入**。
2. 复制 [`clash.css`](./clash.css) 的全部内容粘贴进去并保存。

## 自定义配置

- **更换背景图**：修改 `clash.css` 第 1 节 `body::before`（底层模糊填充留白）和 `body::after`（上层清晰完整展示）两处的 `background-image: url('...')` 链接（或统一改用 `--bg-image` 变量）：
  ```css
  --bg-image: url('https://img.asahisan.top/18.png');
  ```
- **调整卡片透明度**：修改开头的 `--glass-bg`（默认 `rgba(255, 255, 255, 0.55)`，数值越大越白、越小越通透）。
