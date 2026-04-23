# Windows 环境注意事项

> 适用于 Windows 11 + Claude Code (bash shell) 开发环境。

---

## 路径规范

| 场景 | 推荐写法 | 示例 |
|------|---------|------|
| Claude Code / bash | 正斜杠 | `D:/cjh-playbook/workflows/` |
| Python 代码 | 正斜杠 或 `pathlib.Path` | `Path("D:/project/data")` |
| PowerShell | 反斜杠 | `D:\cjh-playbook\workflows\` |
| JSON / YAML 配置 | 正斜杠 或双反斜杠 | `"D:/project"` 或 `"D:\\project"` |

**原则**：能用正斜杠就用正斜杠，仅在 Windows 原生工具（PowerShell、CMD）中使用反斜杠。

---

## Shell 差异

Claude Code 配置的 shell 为 **bash**（Git Bash），日常命令遵循 Unix 语法。手动操作时如果用 PowerShell，注意差异：

| 操作 | bash | PowerShell |
|------|------|------------|
| 列出文件 | `ls -la` | `Get-ChildItem` / `dir` |
| 环境变量 | `export VAR=val` | `$env:VAR = "val"` |
| 空设备 | `/dev/null` | `$null` / `NUL` |
| 管道编码 | 默认 UTF-8 | 需 `[Console]::OutputEncoding` 设置 |

---

## 编码

- **默认使用 UTF-8**（无 BOM），避免 GBK/GB2312 导致的乱码问题
- Python 读写文件时显式指定编码：`open(path, encoding="utf-8")`
- PowerShell 输出中文乱码时：`[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`
- Git 日志中文乱码时：`git config --global core.quotepath false`

---

## 换行符

- 执行 `git config --global core.autocrlf true`
- 效果：提交时 CRLF 自动转 LF，检出时转回 CRLF，仓库统一为 LF

---

## 常用工具路径

| 工具 | 路径（示例，按自己环境替换） |
|------|------|
| Python 3.13 | `C:\Users\{USER}\AppData\Local\Programs\Python\Python313\python.exe` |
| Node.js | 系统 PATH 中（`node --version` 验证） |
| LibreOffice | `C:\Program Files\LibreOffice\program\` |
| Obsidian vault | `E:\{VAULT_PATH}` |
| Git Bash | `C:\Program Files\Git\bin\bash.exe` |
| Claude Code 配置 | `C:\Users\{USER}\.claude\` |

> 将 `{USER}` 替换成你的 Windows 用户名，`{VAULT_PATH}` 替换成你的 Obsidian vault 路径。

---

## 常见问题速查

| 问题 | 解决方法 |
|------|---------|
| 路径含空格或中文 | 双引号包裹：`"E:/Obsidian notes"` |
| LibreOffice 命令行 | `"C:\Program Files\LibreOffice\program\soffice.exe" --headless --convert-to pdf` |
| bash 中访问 D 盘 | `/d/` 或 `D:/` 均可 |
