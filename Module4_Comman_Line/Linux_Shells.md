# Linux Shells
2026/8/16 晴天

## 房间简介
学习脚本编程以及不同类型的 Linux Shell。

## Task1 Introduction to Linux Shells

这段话说的是：**为什么要学命令行（CLI），而不是只用图形界面（GUI）。**

---

### 1. GUI vs CLI 的比喻

它用了一个**餐厅点餐**的比喻：

| 方式 | 比喻 | 说明 |
|------|------|------|
| **GUI（图形界面）** | 坐等服务员上菜 | 点几下鼠标，操作系统帮你把事情做了，简单省事 |
| **CLI（命令行）** | 自己去厨房做饭 | 你直接跟操作系统“对话”，自己操作每一步，更有掌控感 |
| **Shell** | 厨师给的菜谱建议 | 帮你把命令组织起来，让你更高效地“做饭” |

---

### 2. 为什么命令行更好？

- **更高效**：熟练后操作速度远超鼠标点点点
- **更省资源**：不需要加载图形界面，适合服务器或低配置机器
- **更强大**：很多高级功能只有命令行才能做，GUI 根本没提供入口
- **更可控**：每一步都精确执行，不会因为界面卡顿而浪费时间

---

### 3. 电影里的“酷炫终端”是真的

很多电影里黑客狂敲代码的场面，其实就是**真实的 Linux 命令行操作**。Linux 用户确实更喜欢用 CLI 而不是 GUI 来干活。

---

### 4. 这个房间要学什么？

| 学习目标 |
|---------|
| 学习如何与 Linux Shell 交互 |
| 使用基础 Shell 命令 |
| 了解 Linux 中不同类型的 Shell（如 bash、zsh 等） |
| 编写 Shell 脚本 |

### 问题1：
Who is the facilitator between the user and the OS?

答案：Shell

## Task2 How To Interact With a Shell?

### 复习几个基础 Linux 命令

| 命令 | 全称 | 作用 | 示例 |
|------|------|------|------|
| `pwd` | Print Working Directory | 显示当前所在的目录路径 | `pwd` → `/home/user` |
| `cd` | Change Directory | 切换目录 | `cd Desktop` → 进入 Desktop 文件夹 |
| `ls` | List | 列出当前目录下的文件和文件夹 | `ls` → 显示所有内容 |
| `cat` | Concatenate | 显示文件内容 | `cat filename.txt` → 打印文件内容 |
| `grep` | Global Regular Expression Print | 在文件中搜索指定的关键词/模式 | `grep THM dictionary.txt` → 在 dictionary.txt 里找 "THM" |

---

### 重点：`grep` 命令

`grep` 是 Linux 里非常强大的搜索工具，它能在文件里**按关键词或正则表达式**搜索内容，并显示匹配的行。

示例：
```
user@tryhackme:~$ grep THM dictionary.txt
The flag is THM
```
这条命令的意思是：在 `dictionary.txt` 文件中搜索包含 `THM` 的行，然后把那一行输出到屏幕上。

---

### 与本机操作的区别

| 操作 | GUI（图形界面） | CLI（命令行） |
|------|----------------|---------------|
| 看当前在哪个文件夹 | 看窗口标题栏或地址栏 | 输入 `pwd` |
| 进入某个文件夹 | 双击文件夹图标 | 输入 `cd 文件夹名` |
| 看文件夹里有什么 | 看窗口里的图标列表 | 输入 `ls` |
| 打开文件 | 双击文件 | 输入 `cat 文件名` |

**CLI 方式虽然看起来没那么直观，但在远程服务器、自动化脚本、批量处理等场景下效率远超 GUI。**


### 问题1：
What is the default shell in most Linux distributions?

答案：Bash

### 问题2：
Which command utility is used to list down the contents of a directory?

答案：ls

### 问题3：
Which command utility can help you search for anything in a file?

答案：grep

## Task3 Types of Linux Shells
这段内容是在介绍 **Linux 中不同类型的 Shell**，以及它们之间的区别。

---

### 一、如何查看和切换 Shell

| 操作 | 命令 | 说明 |
|------|------|------|
| 查看当前使用的 Shell | `echo $SHELL` | 输出当前 Shell 的路径，如 `/bin/bash` |
| 查看系统已安装的所有 Shell | `cat /etc/shells` | 列出所有可用的 Shell |
| 临时切换到其他 Shell | 直接输入 Shell 名称，如 `zsh` | 当前会话切换到该 Shell |
| 永久更改默认 Shell | `chsh -s /usr/bin/zsh` | 将默认 Shell 改为 zsh |

---

### 二、三种主流 Shell 对比

#### 1. Bash（Bourne Again Shell）

- **地位**：大多数 Linux 发行版的**默认 Shell**
- **特点**：
  - 脚本兼容性最好，文档最丰富
  - 支持 Tab 补全
  - 有命令历史（`history` 命令，上下箭头翻找）
  - 可定制性一般
  - 语法高亮：❌ 不支持（需额外插件）

---

#### 2. Fish（Friendly Interactive Shell）

- **地位**：默认不安装，需要手动安装
- **特点**：
  - **最友好**，适合新手
  - 自带**拼写自动纠正**（输错命令会提示修正）
  - 自带**语法高亮**（不同颜色区分命令、参数、错误）
  - Tab 补全更智能，会基于历史命令给出建议
  - 脚本能力相对较弱

---

#### 3. Zsh（Z Shell）

- **地位**：默认不安装，需要手动安装（macOS 已默认）
- **特点**：
  - **现代 Shell**，结合了 Bash 和 Fish 的优点
  - 高级 Tab 补全
  - 自动拼写纠正
  - 可通过 **oh-my-zsh** 框架进行**高度定制**（主题、插件）
  - 脚本能力强，兼容 Bash 语法
  - 插件太多时可能变慢

---

### 三、对比总结表

| 特性 | Bash | Fish | Zsh |
|------|------|------|-----|
| 默认安装 | ✅ 是 | ❌ 否 | ❌ 否 |
| 脚本能力 | 强（最广泛） | 较弱 | 强（可扩展） |
| Tab 补全 | 基础 | 高级（带建议） | 高级（插件扩展） |
| 拼写纠正 | ❌ | ✅ 自带 | ✅ 插件支持 |
| 语法高亮 | ❌ | ✅ 自带 | ✅ 插件支持 |
| 定制性 | 一般 | 不错 | 极强（oh-my-zsh） |
| 用户友好度 | 一般 | 最友好 | 定制后很友好 |

---

### 四、怎么选？

| 场景 | 推荐 |
|------|------|
| **写脚本/服务器管理** | Bash（兼容性最好，到处都有） |
| **日常交互式使用（新手）** | Fish（开箱即用，最友好） |
| **日常交互式使用（进阶用户）** | Zsh（功能强大，可玩性高） |

---

### 五、这张图说明了什么？

```
Bash = 老牌经典，Linux 默认，写脚本首选
Fish = 友好新手，开箱即用，语法高亮漂亮
Zsh = 现代全能，可定制性强，macOS 默认
```

**核心结论：没有绝对“最好”的 Shell，取决于你的使用场景。** 绝大多数服务器用 Bash，因为它是默认且最兼容的；个人桌面用户可能更喜欢 Fish 或 Zsh 的交互体验。

### 问题1：
Which shell comes with syntax highlighting as an out-of-the-box feature?

答案：Fish

### 问题2：
Which shell does not have auto spell correction?

答案：Bash

### 问题3：
Which command displays all the previously executed commands of the current session?

哪个命令可以显示当前会话中之前执行的所有命令？

答案：history

## Task4 Shell Scripting and Components
这段内容是在教你**如何编写 Bash Shell 脚本**，从最基础的概念到实际动手写一个完整的脚本。

---

### 一、什么是 Shell 脚本？

**Shell 脚本就是一个包含多条命令的文本文件。** 把一系列命令按顺序写在文件里，然后一次性执行这个文件，就相当于依次执行了里面所有的命令。

**为什么要用脚本？**
- 避免重复输入相同的命令（省时间）
- 减少人为错误
- 实现任务自动化

---

### 二、脚本的基本结构

#### 1. 文件扩展名
- Bash 脚本通常以 `.sh` 结尾，比如 `first_script.sh`

#### 2. Shebang（脚本头部声明）
- 脚本的第一行必须是 `#!/bin/bash`
- `#!` 叫 Shebang，后面跟着解释器的路径，告诉系统用哪个 Shell 来执行这个脚本

#### 3. 给脚本添加执行权限
- 脚本创建后默认没有执行权限，需要运行：
  ```bash
  chmod +x 脚本名.sh
  ```

#### 4. 执行脚本
- 使用 `./脚本名.sh` 来执行（`./` 表示在当前目录找这个文件）

---

### 三、脚本的四大核心构件

#### 1. 变量（Variables）

**作用**：存储数据，方便复用。

```bash
#!/bin/bash
echo "Hey, what's your name?"
read name          # read 读取用户输入，存到变量 name 中
echo "Welcome, $name"   # $name 取出变量的值
```

- `read` 命令从键盘读取用户输入
- 使用变量时要在前面加 `$`，如 `$name`

---

#### 2. 循环（Loops）

**作用**：重复执行一段代码。

```bash
#!/bin/bash
for i in {1..10}; do
    echo $i
done
```

- `for i in {1..10}`：变量 `i` 从 1 到 10 依次取值
- `do ... done`：循环体，每次循环执行中间的代码
- 输出：1 到 10 依次打印

---

#### 3. 条件判断（Conditional Statements）

**作用**：根据条件决定执行哪段代码。

```bash
#!/bin/bash
echo "Please enter your name first:"
read name
if [ "$name" = "Stewart" ]; then
    echo "Welcome Stewart! Here is the secret: THM_Script"
else
    echo "Sorry! You are not authorized to access the secret."
fi
```

- `if [ "$name" = "Stewart" ]`：判断变量 `name` 是否等于 `Stewart`
- 条件成立执行 `then` 后面的代码，不成立执行 `else` 后面的代码
- `fi` 结束条件判断

---

#### 4. 注释（Comments）

**作用**：给代码加说明，提升可读性。

```bash
# 这是注释，不会被执行
echo "Hello"   # 写在命令后面也可以
```

- 注释以 `#` 开头，不会影响脚本运行
- 好的脚本应该有适当的注释，方便自己和他人理解

---

### 四、完整对照表

| 构件 | 关键符号/命令 | 作用 |
|------|-------------|------|
| Shebang | `#!/bin/bash` | 指定用什么 Shell 执行 |
| 变量 | `变量名=值`、`$变量名` | 存储和读取数据 |
| 输入 | `read 变量名` | 从键盘读取用户输入 |
| 循环 | `for...do...done` | 重复执行代码 |
| 条件判断 | `if...then...else...fi` | 按条件分支执行 |
| 注释 | `# 注释内容` | 给代码加说明 |
| 执行权限 | `chmod +x 脚本.sh` | 让脚本可以被执行 |
| 运行脚本 | `./脚本.sh` | 执行当前目录下的脚本 |

---

### 五、核心思想

> **脚本 = 把你想手动敲的命令，提前写在文件里，让计算机自动帮你执行。**

从最简单的 "Hello World" 开始，逐步加入变量、循环、条件判断，脚本就能处理越来越复杂的任务。

### 问题1：What is the shebang used in a Bash script?

答案：#!/bin/bash

### 问题2：Which command gives executable permissions to a script?

答案：chmod +x

### 问题3：Which scripting functionality helps us configure iterative tasks?
哪种脚本功能可以帮助我们配置迭代（重复性）任务？

答案：loops

## Task5 The Locker Script
这段内容讲的是一个**综合练习**，它把之前学的**变量、循环、条件判断**组合起来，写了一个实用的“银行保险柜验证脚本”。

---

### 一、脚本的需求（你要实现什么功能）

设计一个脚本，模拟银行保险柜的**身份验证系统**：

| 验证项 | 正确值 |
|--------|--------|
| 用户名（Username） | `John` |
| 公司名（Company name） | `Tryhackme` |
| PIN 码 | `7385` |

- 脚本运行时，依次询问用户这三个信息。
- 如果**三项全部匹配** → 显示 `Authentication Successful. You can now access your locker, John.`
- 如果有**任何一项不匹配** → 显示 `Authentication Denied!!`

---

### 二、脚本代码逐行解析

#### 第 1 部分：Shebang
```bash
#!/bin/bash
```
指定用 Bash 执行这个脚本。

---

#### 第 2 部分：定义变量（初始化为空）
```bash
username=""
companyname=""
pin=""
```
提前声明三个变量，稍后用来存储用户输入。

---

#### 第 3 部分：循环（依次询问三个问题）
```bash
for i in {1..3}; do
    if [ "$i" -eq 1 ]; then
        echo "Enter your Username:"
        read username
    elif [ "$i" -eq 2 ]; then
        echo "Enter your Company name:"
        read companyname
    else
        echo "Enter your PIN:"
        read pin
    fi
done
```

这个循环做了 3 件事：

| 循环次数 | `$i` 的值 | 执行的动作 |
|---------|-----------|-----------|
| 第 1 次 | 1 | 询问用户名 → 存入 `username` |
| 第 2 次 | 2 | 询问公司名 → 存入 `companyname` |
| 第 3 次 | 3 | 询问 PIN 码 → 存入 `pin` |

**注意**：这里用 `-eq` 比较数字（等于），和后面比较字符串用的 `=` 不同。

---

#### 第 4 部分：最终验证（条件判断）
```bash
if [ "$username" = "John" ] && [ "$companyname" = "Tryhackme" ] && [ "$pin" = "7385" ]; then
    echo "Authentication Successful. You can now access your locker, John."
else
    echo "Authentication Denied!!"
fi
```

- `&&` 表示“并且”：三个条件**全部成立**才通过
- 如果任何一个不匹配，就显示 `Authentication Denied!!`

---

### 三、脚本执行示例

示例里输入了：
- 用户名：`John` ✅
- 公司名：`Tryhackme` ✅
- PIN：`1349` ❌（正确是 7385）

所以输出：
```
Authentication Denied!!
```

---

### 四、这个脚本教你什么？

| 知识点 | 在脚本中的体现 |
|--------|---------------|
| **Shebang** | `#!/bin/bash` |
| **变量** | `username`、`companyname`、`pin` |
| **循环** | `for i in {1..3}` 依次问三个问题 |
| **条件判断（嵌套）** | 循环里用 `if-elif-else` 区分第几次循环 |
| **条件判断（最终验证）** | 用 `&&` 同时检查三个条件是否匹配 |
| **用户输入** | `read` 读取输入 |
| **输出** | `echo` 显示信息 |


## Task6 Practical Exercise
这段内容是告诉你如何**修改脚本并执行它来找到 Flag**。

---

### 一、任务目标

在靶机的 `/home/user` 目录下有一个脚本文件，它的作用是：
> **在 `/var/log` 目录下所有 `.log` 文件中，搜索一个特定的关键词（Flag）。**

你需要：
1. **修改脚本**（脚本里有些地方是空的，需要你填上正确的值）
2. **运行脚本**，找到 Flag

---

### 二、前置步骤

#### 1. 连接到靶机（Task #2 里已经教过）
- 用户名：`user`
- 密码：`user@Tryhackme`

#### 2. 切换到 root 用户（推荐）
因为 `/var/log` 目录里的日志文件通常需要 root 权限才能读取，所以建议先提权：
```bash
sudo su
```
输入密码：`user@Tryhackme`

切换成功后，提示符会从：
```
user@tryhackme:~$
```
变成：
```
root@tryhackme:/home/user#
```

---

### 三、脚本里需要修改什么？

题目给出了三个关键信息：

| 信息 | 值 |
|------|-----|
| **Flag 关键词** | `thm-flag01-script` |
| **搜索目录** | `/var/log` |
| **文件类型** | `.log` 结尾的文件 |
| **提示** | 找到脚本里的空双引号 `" "`，把内容填进去，**不要留空格** |

也就是说，脚本里大概率有这样一行：
```bash
grep -r " " /path/to/directory/*.log
```
或者：
```bash
search=""
directory=""
```
你需要把：
- `" "` 改成 `"thm-flag01-script"`
- 目录路径改成 `/var/log`

**注意**：填的时候不要留空格，比如 `thm-flag01-script` 前后不能有空格。

---

### 四、操作步骤总结

| 步骤 | 命令/操作 |
|------|----------|
| 1 | SSH 连接靶机（`user` / `user@Tryhackme`） |
| 2 | `sudo su` → 输入密码，变成 root |
| 3 | `cd /home/user` → 进入脚本所在目录 |
| 4 | `ls` → 查看脚本文件名 |
| 5 | `nano 脚本名.sh` → 编辑脚本 |
| 6 | 找到空双引号 `" "`，填上 `thm-flag01-script`（不要空格） |
| 7 | 找到目录路径，填上 `/var/log` |
| 8 | for file in "$directory"/*.log; do |
| 9 | `Ctrl+X` → `Y` → `Enter` 保存 |
| 10 | `chmod +x 脚本名.sh` → 给执行权限 |
| 11 | `./脚本名.sh` → 执行脚本 |
| 12 | 脚本会输出包含 Flag 的那一行，复制出来填答案 |

### 问题1：Which file has the keyword?

答案：authentication.log

### 问题2：Where is the cat sleeping?

答案：under the table

解题过程：

（用 grep 或 cat 去找某个文件里的内容。）

root@tryhackme:/home/user# grep -r "cat" /var/log/

