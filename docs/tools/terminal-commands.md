# 💻 终端命令备忘录

## Windows PowerShell

```powershell
Get-ChildItem          # 列出文件 (ls)
Set-Location <path>    # 切换目录 (cd)
Get-Content <file>     # 查看文件内容 (cat)
Select-String <pat>    # 搜索文本 (grep)
Remove-Item <file>     # 删除文件 (rm)
New-Item <name>        # 创建文件/目录
```

## 常用快捷键

| 快捷键 | 作用 |
|--------|------|
| `Ctrl + C` | 中断当前命令 |
| `Ctrl + D` | 退出 shell |
| `↑ / ↓` | 历史命令 |
| `Tab` | 自动补全 |
| `Ctrl + L` | 清屏 |

## 小技巧

```powershell
# 查看命令路径
(Get-Command git).Source

# 管道符过滤
Get-ChildItem | Where-Object { $_.Length -gt 1MB }

# 递归搜索文件
Get-ChildItem -Recurse -Filter "*.md"
```
