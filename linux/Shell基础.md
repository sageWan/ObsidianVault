---
aliases: [Shell基础, shell, bash]
tags: [linux, shell, 基础]
---

# Shell 基础

Shell 通用机制：重定向、管道、通配符、变量与快捷键。返回 [[索引]]。

## 一、输入输出与管道

```bash
cmd > file          # 标准输出覆盖写入文件
cmd >> file         # 追加写入
cmd 2> err.log      # 标准错误写入文件
cmd 2>&1            # 错误合并到标准输出
cmd &> all.log      # 全部输出写入（等价 > all.log 2>&1）
cmd < file          # 从文件读入
cmd1 | cmd2         # 管道：前一个输出作为后一个输入
cmd1 && cmd2        # 前者成功才执行后者
cmd1 || cmd2        # 前者失败才执行后者
```

文件描述符：`0` stdin、`1` stdout、`2` stderr。

## 二、通配符与引号

| 符号 | 含义 |
|---|---|
| `*` | 任意多个字符 |
| `?` | 任意一个字符 |
| `[abc]` | 括号内任一字符 |
| `~` | 用户主目录 |
| `$` | 变量展开 |
| `"..."` | 双引号，变量会展开 |
| `'...'` | 单引号，原样不展开 |
| `\` | 转义 |

## 三、环境变量

```bash
echo $PATH           # 查看 PATH
export VAR=value     # 设置并导出环境变量
env                  # 查看全部环境变量
unset VAR            # 删除变量
source ~/.bashrc     # 重新加载配置（等同 . ~/.bashrc）
alias ll='ls -alh'   # 设置别名
```

配置文件：`~/.bashrc`（交互 shell）、`~/.bash_profile` / `~/.profile`（登录 shell）、`/etc/profile`（全局）。

## 四、快捷键（Bash readline）

| 快捷键 | 作用 |
|---|---|
| `Ctrl+C` | 终止当前命令 |
| `Ctrl+D` | 退出 / EOF |
| `Ctrl+Z` | 暂停作业（见 [[进程管理]]） |
| `Ctrl+L` | 清屏 |
| `Ctrl+A` / `Ctrl+E` | 光标到行首 / 行尾 |
| `Ctrl+U` / `Ctrl+K` | 删除光标前 / 后内容 |
| `Ctrl+R` | 搜索历史命令 |
| `!!` | 重复上一条命令 |

## 五、常用小技巧

```bash
history | grep ssh          # 查历史命令
type ls                     # 查看命令是内建/外置/别名
man bash                    # 查看手册（按 q 退出）
command -v python3          # 检查命令是否存在
```

## 参考

- GNU Bash 手册：<https://www.gnu.org/software/bash/manual/>
- Bash 参考手册（中文速查）：<https://man7.org/linux/man-pages/man1/bash.1.html>
