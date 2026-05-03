# PowerToys 完全指南：28+ 个你可能不知道的 Windows 效率工具

**PowerToys 是微软官方出品的免费工具集。如果你的 Windows 11 还没装，你少用了至少 10 个能显著提升效率的功能。**

本文覆盖 PowerToys v0.89+ 全部工具，按使用频率排序。

---

## 安装

```bash
winget install Microsoft.PowerToys
```

或从 [GitHub Releases](https://github.com/microsoft/PowerToys/releases) 下载安装包。

安装后右下角会出现 PowerToys 图标，右键 → 设置进入控制面板。

---

## 一、每天都会用的（核心 6 件套）

### 1. Always On Top（始终置顶）
**快捷键：Win+Ctrl+T**

让任何窗口固定在所有窗口之上。适合：参考文档对照工作、视频会议时记笔记、监控面板。

边框会变成蓝色提示已置顶。再按一次取消。

### 2. FancyZones（窗口分区管理器）
**快捷键：Win+Shift+`（反引号，拖拽窗口时）**

比 Windows 原生 Snap Layouts 强大得多：
- 自定义任意网格布局（3 列、上方大窗下方两小窗、十字分割）
- 不同虚拟桌面可有不同布局
- 窗口拖入区域时自动吸附
- 支持多显示器独立配置

**最佳配置：** 超宽屏用 3 列布局，16:9 用"左大右两小"布局。

### 3. Text Extractor（OCR 文字提取）
**快捷键：Win+Shift+T**

框选屏幕任意区域，自动识别并复制其中的文字。支持中文。

**实际用途：** 从图片/PDF/视频/无法选中的对话框中提取文字。比 Snipping Tool 的 OCR 更快捷（省去截图步骤）。

### 4. PowerRename（批量重命名）
**右键菜单：PowerRename**

在文件资源管理器中选中多个文件 → 右键 → PowerRename：
- 正则表达式查找替换（比如把 `IMG_2026(.*).jpg` 改成 `东京旅行_$1.jpg`）
- 大小写转换
- 数字序列化（file_01, file_02, file_03）
- 实时预览修改结果

### 5. Keyboard Manager（键盘映射器）

将任意键映射到另一个键或快捷键。应用场景：
- 把 Caps Lock 映射为 Ctrl（程序员标配）
- 把不常用的 Insert/Scroll Lock 映射为音量控制
- 创建全局快捷键（比如 Win+Alt+N 打开记事本）
- **支持应用级映射**：在特定应用中启用不同映射

### 6. PowerToys Run（快速启动器）
**快捷键：Alt+Space**

类似 macOS Spotlight 的快速启动栏：
- 启动应用、打开文件、搜索文件夹
- 快速计算（输入 `=2+2`）
- 执行系统命令（`>shutdown /s /t 60`）
- 单位换算（`10 usd to cny`）
- 注册表搜索、Windows 设置跳转
- 插件系统：支持 VS Code 最近项目、OneNote 页面、Windows 服务

---

## 二、经常用到的（进阶 8 件套）

### 7. Color Picker（颜色选择器）
**快捷键：Win+Shift+C**

鼠标悬浮在任何位置获取颜色值（HEX/RGB/HSL/CMYK），自动复制到剪贴板。设计师和前端开发的利器。

### 8. Image Resizer（批量图片缩放）
**右键菜单：调整图片大小**

选中图片 → 右键 → 调整图片大小：
- 预设尺寸（小/中/大/手机/自定义）
- 可覆盖原文件或生成副本
- 支持 PNG/JPEG/TIFF/BMP

### 9. Paste as Plain Text（纯文本粘贴）
**快捷键：Win+Ctrl+Alt+V**

粘贴时自动去除所有格式。比每次用 Ctrl+Shift+V 更省事——直接替换 Ctrl+V 的行为（可选）。

### 10. File Locksmith（文件占用查看器）
**右键菜单：什么进程在使用此文件？**

删除/重命名文件时提示"文件正在使用中"？右键查看是哪个进程锁定了它，一键结束。

### 11. Mouse Utilities（鼠标增强）

三个子功能：
- **查找鼠标（Ctrl 两次）**：屏幕变暗聚光鼠标位置，演示/教学神器
- **鼠标荧光笔（Win+Shift+H）**：左键/右键点击时显示黄色/蓝色光圈
- **鼠标跳转（Win+Shift+D）**：大屏快速跳转鼠标

### 12. Environment Variables（环境变量编辑器）

比 Windows 原生编辑器的改进：
- 搜索变量
- 多行编辑（不再挤在一个小文本框里）
- 按 Profile 管理（用户变量 vs 系统变量分开展示）

### 13. Peek（文件快速预览）
**快捷键：Ctrl+Space**

在文件资源管理器中选中文件，按 Ctrl+Space 快速预览内容。支持：
- 图片、Markdown、代码文件、纯文本
- 不支持 PDF/Office（需安装 WebView2 和 Office）

比 Mac 的 Quick Look 功能少一些（不支持 PSD/AI），但代码和文本预览是刚需。

### 14. Awake（保持唤醒）

系统托盘一键阻止电脑休眠/锁屏。临时用比改电源设置方便得多。

---

## 三、特定场景工具

### 15. Crop and Lock（裁剪并固定）
**快捷键：Win+Ctrl+Shift+R**

裁剪一个窗口的特定区域，裁剪后的缩略图浮动在桌面上。适合看在线会议时固定讲稿区域。

### 16. Screen Ruler（屏幕标尺）
**快捷键：Win+Shift+M**

在屏幕上显示像素级测量标尺。支持水平/垂直/矩形测量。

### 17. Hosts File Editor（Hosts 编辑器）

图形化编辑 `C:\Windows\System32\drivers\etc\hosts` 文件。比用记事本+管理员权限方便。

### 18. Registry Preview（注册表预览）

预览 `.reg` 文件内容，显示哪些键值会被添加/修改/删除，再决定是否导入。

### 19. Quick Accent（重音字符输入）

按住字母键+空格键：显示该字母的所有变音版本（é、è、ê、ë 等），适用于多语言输入。

### 20. Mouse Without Borders（无界鼠标）

用一套键鼠控制最多 4 台电脑。鼠标移到屏幕边缘自动跳到另一台电脑。支持剪贴板共享和文件拖拽传输。比 Remote Desktop 轻量得多，适合多机开发者。

---

## 四、省电 & 实验性工具

### 21. Video Conference Mute（会议静音）
**快捷键：Win+Shift+A / Win+Shift+O**

全局静音麦克风或关闭摄像头，不管你当前用的是 Teams、Zoom 还是微信。比找会议软件的静音按钮快。

### 22-28. 其他实验性工具

PowerToys 中还有更多实验性功能和社区贡献工具（在设置 → 仪表板 → 启用实验中开启）。

---

## 五、你应该打开哪些？

| 优先级 | 工具 | 理由 |
|--------|------|------|
| **必开** | PowerToys Run, FancyZones, Text Extractor, Keyboard Manager | 每天省 20+ 次鼠标操作 |
| **强烈推荐** | Always On Top, PowerRename, Color Picker, Paste as Plain Text | 特定场景效率翻倍 |
| **按需** | Peek, File Locksmith, Awake, Image Resizer, Hosts Editor | 需要时才用 |
| **多机用户** | Mouse Without Borders | 一套键鼠控所有机器 |

---

## 相关资源

- [PowerToys 官方文档](https://learn.microsoft.com/en-us/windows/powertoys/)
- [PowerToys GitHub](https://github.com/microsoft/PowerToys) — 开源，106K+ Stars
- [Windows 11 隐私深度解析](https://github.com/3612hdu/windows-privacy-guide) — 了解你的数据流向
- [Windows 11 2026 更新故障排查](https://github.com/3612hdu/windows-fix) — 当前已知问题及修复

---

*本文基于 PowerToys v0.89 (2026 年 3 月版) 编写。PowerToys 每月更新，新功能持续加入。*
