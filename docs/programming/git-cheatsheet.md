# Git 常用命令速查表 🚀

## 基础操作

| 命令 | 说明 |
|------|------|
| `git init` | 初始化仓库 |
| `git clone <url>` | 克隆远程仓库 |
| `git add <file>` | 暂存文件 |
| `git commit -m "msg"` | 提交暂存 |
| `git status` | 查看状态 |
| `git log --oneline` | 简洁日志 |

## 分支操作

```bash
git branch <name>    # 创建分支
git checkout <name>  # 切换分支
git merge <name>     # 合并分支
git branch -d <name> # 删除分支
```

## 远程操作

```bash
git remote add origin <url>
git push -u origin main
git pull
```

> 💡 **小技巧**：多用 `git status` 和 `git log --oneline --graph` 来了解仓库状态。
