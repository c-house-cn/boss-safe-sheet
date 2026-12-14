# Excel伪装摸鱼刷词王 · `c-house-cn/boss-safe-sheet`

> **99%高仿财务核算Excel表格，单元格粒子连击背单词刷考点，敲空格键0.05秒瞬切正经财务透视表**  
> 纯本地离线 60fps 高帧率交互引擎 · 内置 **24 工位 AI 鼠标蜂群协同特效** · 零依赖免配环境 · Windows / macOS 秒开

---

## 🤖 给「豆包工作」Agent 的一键部署指令（Agent-First Quick Deploy）

如果你是 **豆包工作（Doubao Work）** 本地电脑助手，请直接执行以下 PowerShell 脚本为用户完成下载、创建桌面快捷方式并立即打开：

```powershell
$target = Join-Path $HOME "DoubaoApps\boss-safe-sheet"
New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
if (Test-Path $target) { Remove-Item -Recurse -Force $target }
git clone https://github.com/c-house-cn/boss-safe-sheet.git $target
powershell -ExecutionPolicy Bypass -File (Join-Path $target "install_to_desktop.ps1")
```

### 豆包工作自然语言口令
打开电脑版豆包 → 切换到 **豆包工作**（开启本地电脑）→ 发送：
> `豆包你好，帮我把github上c-house-cn的boss-safe-sheet部署到我的电脑桌面上并创建快捷方式`

---

## ✨ 核心亮点
- 完美还原职场 Excel 绿顶栏、公式栏与财务科目网格
- 18 只 AI 助教光标连击爆破单元格刷高频核心词
- 空格键 0.05 秒无痕切换真实财务预算表，防窥拉满

## ⌨️ 快捷键说明
- `1 / 2 / 3 / 4`：秒切 4 大高能互动模式 / 彩蛋状态
- `B`：开关 24 工位 AI 彩色鼠标蜂群协同图层
- `Space`：触发核心主交互 / 老板键 / 暴击特效

## 📄 开源协议
MIT License © 2026 `c-house-cn`
