Windows 11。沿用当前 Shell，不明时先确认类型和版本。跨 PowerShell、Git Bash、WSL 调用须按两侧规则处理参数引用、变量展开和路径转换。

- 搜文本首选 `rg`，找文件用 `rg --files`。
- 编辑保留原编码、BOM 状态和换行。
- 删除、递归移动或批量覆盖时，在同一 Shell 内先核验目标绝对路径和操作范围，再执行。
- 找不到工具先查命令解析和 PATH（PowerShell 用 `Get-Command <name> -All`，Bash 用 `type -a <name>`）。按需查 `D:\runtime\cli`、`mise ls`、`coreutils.exe --list`。WSL 内单独确认。

## PowerShell

- 首选原生 cmdlet，文件操作首选 `-LiteralPath`。
- 后续步骤依赖上一步成功时，按外部程序的退出码语义检查 `$LASTEXITCODE`，cmdlet 用 `-ErrorAction Stop` 等处理错误。5.1 不支持 `&&`、`||`。
- 读 UTF-8 文件须指定 `-Encoding UTF8`，5.1 用此参数写回会加 BOM。
