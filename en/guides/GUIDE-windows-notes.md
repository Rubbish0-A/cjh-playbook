# Windows Environment Notes

> Applicable to: Windows 11 + Claude Code (bash shell) development environment.

---

## Path Conventions

| Context | Recommended style | Example |
|---------|------------------|---------|
| Claude Code / bash | Forward slashes | `D:/cjh-playbook/workflows/` |
| Python code | Forward slashes or `pathlib.Path` | `Path("D:/project/data")` |
| PowerShell | Backslashes | `D:\cjh-playbook\workflows\` |
| JSON / YAML config | Forward slashes or escaped backslashes | `"D:/project"` or `"D:\\project"` |

**Rule**: use forward slashes whenever possible. Reserve backslashes for Windows-native tools (PowerShell, CMD) only.

---

## Shell Differences

Claude Code is configured to use **bash** (Git Bash). Daily commands follow Unix syntax. If you use PowerShell manually, be aware of the differences:

| Operation | bash | PowerShell |
|-----------|------|------------|
| List files | `ls -la` | `Get-ChildItem` / `dir` |
| Environment variable | `export VAR=val` | `$env:VAR = "val"` |
| Null device | `/dev/null` | `$null` / `NUL` |
| Pipe encoding | UTF-8 by default | Requires `[Console]::OutputEncoding` setting |

---

## Encoding

- **Default: UTF-8** (no BOM) — avoid GBK/GB2312 to prevent garbled text
- When reading/writing files in Python, specify encoding explicitly: `open(path, encoding="utf-8")`
- When PowerShell outputs garbled Chinese: `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`
- When git logs show garbled Chinese: `git config --global core.quotepath false`

---

## Line Endings

- Run `git config --global core.autocrlf true`
- Effect: CRLF is automatically converted to LF on commit; converted back to CRLF on checkout. The repo stores LF uniformly.

---

## Common Tool Paths

| Tool | Path (example — replace with your own environment) |
|------|----------------------------------------------------|
| Python 3.13 | `C:\Users\{USER}\AppData\Local\Programs\Python\Python313\python.exe` |
| Node.js | In system PATH (`node --version` to verify) |
| LibreOffice | `C:\Program Files\LibreOffice\program\` |
| Obsidian vault | `E:\{VAULT_PATH}` |
| Git Bash | `C:\Program Files\Git\bin\bash.exe` |
| Claude Code config | `C:\Users\{USER}\.claude\` |

> Replace `{USER}` with your Windows username and `{VAULT_PATH}` with your Obsidian vault path.

---

## Common Issues Quick Reference

| Issue | Solution |
|-------|---------|
| Path contains spaces or non-ASCII characters | Wrap in double quotes: `"E:/Obsidian notes"` |
| LibreOffice command line | `"C:\Program Files\LibreOffice\program\soffice.exe" --headless --convert-to pdf` |
| Accessing drive D in bash | Both `/d/` and `D:/` work |
