# Windows PowerShell

2026/08/14 中小雨

## 房间简介

发现PowerShell中的'力量'，并学习它的基础知识。

## Task1 Introduction
知道 PowerShell 是什么，并且学会使用它


## Task2 What Is PowerShell
CMD：你查一个进程，它给你吐一堆文本，你要自己去抠字眼找信息。

PowerShell：你查一个进程，它返回一个进程对象，这个对象自带属性（如进程名、ID、内存占用）和方法（如直接停止它）。你要什么直接拿，不用费劲去解析文本。

PowerShell比CMD强大得多，因为它处理的是“对象”，而不是纯文本，操作起来更智能、更省事。

问题1:

What do we call the advanced approach used to develop PowerShell?

开发 PowerShell 时采用的那种先进方法叫什么？

答案：object-oriented （面向对象）

## Task3 PowerShell Basics
### 1. 怎么打开PowerShell（多种方式）

- 开始菜单搜 powershell
- Win + R 运行 powershell
- 文件管理器地址栏直接输 powershell
- 任务管理器 → 运行新任务 → powershell
- 最关键的：在CMD里直接敲 powershell 回车（实验环境用的就是这种方式）

启动后提示符从 C:\> 变成 PS C:\>，就说明进PowerShell了。

### 2. 核心语法规则：动词-名词（Verb-Noun）
PowerShell的命令叫 cmdlet（读作 command-let）。

所有cmdlet都遵循 动词-名词 的命名格式，一看就懂是干嘛的：

- Get-Content → 获取文件内容
- Set-Location → 切换目录

这种命名非常规范，学一个就能猜到其他命令的用法。

### 3. 三个最基础的必备命令（工具箱三件套）

| 命令 | 作用 | 类比 |
|------|------|------|
| `Get-Command` | 列出当前所有可用的命令（cmdlet、函数、别名等） | 相当于“目录”，看有什么工具可用 |
| `Get-Help` | 查看某个命令的详细帮助，包括用法、参数、示例 | 相当于“说明书”，不会用就查它 |
| `Get-Alias` | 列出所有别名（快捷方式），比如 `cd` 其实是 `Set-Location` 的别名 | 让你知道CMD老命令在PowerShell里对应什么 |

### 问题1：
How would you retrieve a list of commands that start with the verb Remove? [for the sake of this question, avoid the use of quotes (" or ') in your answer]

你如何获取一个以动词 Remove 开头的命令列表？【为了这道题，回答时不要使用引号（" 或 '）】

答案：Get-Command -Name Remove*

### 问题2：

What cmdlet has its traditional counterpart echo as an alias?

哪个cmdlet（PowerShell命令）的传统对应命令（即CMD里的echo）被当作它的别名（alias）？

答案：Write-Output

### 问题3：
What is the command to retrieve some example usage for the cmdlet New-LocalUser?

用什么命令可以查看 New-LocalUser 这个 cmdlet 的一些用法示例？

答案：Get-Help New-LocalUser -examples

## Task4 Navigating the File System and Working with Files

PowerShell 用一套命令就能搞定文件和目录的所有操作（创建、删除、复制、移动、查看），而传统 CMD 需要用不同的命令分别处理文件和文件夹。

### 1. 浏览目录 - `Get-ChildItem`
- 相当于 CMD 里的 `dir` 或 Linux 里的 `ls`
- 列出指定路径下的文件和文件夹
- 如果不写路径，就显示当前目录的内容

### 2. 切换目录 - `Set-Location`
- 相当于 CMD 里的 `cd`
- 改变当前工作目录

### 3. 创建项目 - `New-Item`
- **统一命令**创建文件和文件夹
- 通过 `-ItemType "Directory"` 创建文件夹
- 通过 `-ItemType "File"` 创建文件
- CMD 里创建文件夹用 `mkdir`，创建文件要用别的方式，PowerShell 一个命令全搞定

### 4. 删除项目 - `Remove-Item`
- **统一命令**删除文件和文件夹
- CMD 里删文件夹用 `rmdir`，删文件用 `del`，PowerShell 一个 `Remove-Item` 全搞定

### 5. 复制和移动 - `Copy-Item` 和 `Move-Item`
- `Copy-Item` 相当于 CMD 的 `copy`
- `Move-Item` 相当于 CMD 的 `move`
- 同样支持文件和目录

### 6. 查看文件内容 - `Get-Content`
- 相当于 CMD 的 `type` 或 Linux 的 `cat`
- 把文件内容打印到屏幕上

---

### 核心优势：

| 操作 | CMD（分开的命令） | PowerShell（统一命令） |
|------|------|------|
| 创建文件夹 | `mkdir` | `New-Item -ItemType Directory` |
| 创建文件 | 没有直接命令（要用 `echo` 或 `copy con`） | `New-Item -ItemType File` |
| 删除文件夹 | `rmdir` | `Remove-Item` |
| 删除文件 | `del` | `Remove-Item` |

**PowerShell 的理念：不管操作的是文件还是文件夹，用同一套命令，只需要改 `-ItemType` 参数就行。**

**总结：学完这一段，你就能用 PowerShell 像在文件管理器里一样自由地浏览、创建、删除、复制、移动、查看文件和文件夹了。而且命令更统一、更好记。** 


### 问题1：
What cmdlet can you use instead of the traditional Windows command type?

答案：Get-Content

### 问题2：
What PowerShell command would you use to display the content of the "C:\Users" directory? [for the sake of this question, avoid the use of quotes (" or ') in your answer]

答案： Get-ChildItem -Path C:\Users

### 问题3：
How many items are displayed by the command described in the previous question?

答案：4

## Task5 Piping, Filtering, and Sorting Data

管道（`|`）能把一个命令的输出直接喂给下一个命令当输入。PowerShell 的管道传的是**对象**（不只是文本），所以筛选和处理数据非常灵活强大。

**管道符号：`|`**

- 左边命令的输出 → 自动传给右边命令作为输入
- 好处：不用中间文件，一条命令链就能完成复杂操作

**PowerShell 管道的优势：**

| 传统CMD / Linux | PowerShell |
|----------------|------------|
| 传的是**纯文本**，需要写正则或工具解析 | 传的是**对象**，自带属性和方法，直接按属性筛选 |
| `dir | findstr "txt"` 麻烦 | `Get-ChildItem | Where-Object Extension -eq ".txt"` 精确 |

---

### 介绍的命令

**1. `Sort-Object` —— 排序**
- 按指定属性排序，比如按文件大小（`Length`）
```powershell
Get-ChildItem | Sort-Object Length
```

**2. `Where-Object` —— 筛选（最重要）**
- 只返回符合条件的对象
- 配合比较运算符：

| 运算符 | 含义 |
|--------|------|
| `-eq` | 等于 |
| `-ne` | 不等于 |
| `-gt` | 大于 |
| `-ge` | 大于等于 |
| `-lt` | 小于 |
| `-le` | 小于等于 |
| `-like` | 匹配通配符模式 |

示例：
```powershell
# 只显示 .txt 文件
Get-ChildItem | Where-Object -Property "Extension" -eq ".txt"

# 名字以 ship 开头的文件
Get-ChildItem | Where-Object -Property "Name" -like "ship*"
```

**3. `Select-Object` —— 选择属性或限制数量**
- 只显示你感兴趣的属性列
- 或只取前 N 条
```powershell
# 只显示文件名和大小
Get-ChildItem | Select-Object Name,Length

# 只取最大的1个文件
Get-ChildItem | Sort-Object Length -Descending | Select-Object -First 1
```

**4. `Select-String` —— 在文件内容里搜文本**
- 相当于 Linux 的 `grep` 或 CMD 的 `findstr`
- 支持正则表达式
```powershell
Select-String -Path ".\captain-hat.txt" -Pattern "hat"
# 在文件中搜索包含 "hat" 的行
```

---

### 综合示例

**任务：找出当前目录下最大的文件**

```powershell
Get-ChildItem | Sort-Object Length -Descending | Select-Object -First 1
```

逐步拆解：
1. `Get-ChildItem` → 获取当前目录所有文件/文件夹（作为对象）
2. `Sort-Object Length -Descending` → 按大小**从大到小**排序
3. `Select-Object -First 1` → 只取第1个（即最大的）

**这就是管道的威力：一条命令链搞定完整任务，比CMD要写多步操作方便太多了。**

---

### 总结

| 命令 | 作用 | 类比 |
|------|------|------|
| `Sort-Object` | 排序 | 排序 |
| `Where-Object` | 按条件筛选 | 过滤 |
| `Select-Object` | 选属性 / 取前N条 | 投影 + 限制 |
| `Select-String` | 在文件中搜索文本 | `grep` / `findstr` |


### 问题1：
How would you retrieve the items in the current directory with size greater than 100? [for the sake of this question, avoid the use of quotes (" or ') in your answer]

你如何获取当前目录下大小大于 100 的项目（文件/文件夹）？【为了这道题，回答时不要使用引号（" 或 '）】

答案：Get-ChildItem | Where-Object -Property Length -gt 100



## Task6 System and Network Information

PowerShell 提供了一系列命令，让你**一条指令就能查到系统的全面信息**（硬件、操作系统、用户账户、网络配置等），比传统 CMD 工具更详细、更强大。

### 1. 查看系统全面信息 - `Get-ComputerInfo`
- **作用**：获取计算机的完整配置信息
- **包含内容**：操作系统版本、硬件规格、BIOS详情、安装日期、产品ID等
- **相当于**：CMD里的 `systeminfo`，但`Get-ComputerInfo`信息更全

### 2. 查看本地用户账户 - `Get-LocalUser`
- **作用**：列出系统上所有的本地用户账户
- **显示内容**：用户名、是否启用（Enabled）、描述（Description）
- **相当于**：CMD里的 `net user`，但输出更清晰、更结构化

### 3. 查看网络配置 - `Get-NetIPConfiguration`
- **作用**：查看网络接口的详细配置
- **包含内容**：接口别名、IP地址、DNS服务器、默认网关等
- **相当于**：CMD里的 `ipconfig /all`，但更结构化

### 4. 查看IP地址详情 - `Get-NetIPAddress`
- **作用**：查看系统上配置的所有IP地址（包括IPv4和IPv6）
- **包含内容**：IP地址、接口索引、地址族（IPv4/IPv6）、前缀长度、地址状态等
- **特点**：不仅显示当前活跃的，也显示未激活的地址

---

### 对照表（CMD vs PowerShell）

| 目的 | CMD命令 | PowerShell命令 | PowerShell优势 |
|------|---------|----------------|----------------|
| 查看系统信息 | `systeminfo` | `Get-ComputerInfo` | 信息更全面，结构化输出 |
| 查看本地用户 | `net user` | `Get-LocalUser` | 输出清晰，可直接筛选 |
| 查看网络配置 | `ipconfig /all` | `Get-NetIPConfiguration` | 结构化对象，方便管道筛选 |
| 查看IP地址 | `ipconfig`（有限） | `Get-NetIPAddress` | 包含所有IP地址的完整信息 |

---

### 核心思想

**PowerShell 的"对象"优势再次体现：**

| 传统CMD | PowerShell |
|---------|------------|
| 输出是一堆**文本**，你得自己找关键信息 | 输出是**对象**，每个属性都分离出来 |
| 想筛选某个信息？得用 `findstr` 抠文字 | 想筛选？直接 `Where-Object` 按属性过滤 |
| 信息分散在不同命令里 | 每个命令专注于一类信息，输出结构化 |

---

**举例：** 想找出所有启用的本地用户：
```powershell
Get-LocalUser | Where-Object Enabled -eq $true
```
这种操作在CMD里几乎没法优雅地实现。

### 问题1：
Other than your current user and the default "Administrator" account, what other user is enabled on the lab machine?

（在 powershell里运行命令 get-localuser ，Enabled 为 True 的账户）

答案：p1r4t3

### 问题2：
This lad has hidden his account among the others with no regard for our beloved captain! What is the motto he has so bluntly put as his account's description?

这家伙把他的账户藏在了其他账户里，完全没把咱们敬爱的船长放在眼里！他明目张胆地写在账户描述（Description）里的那句座右铭（motto）是什么？

答案：A merry life and a short one.

### 问题3：
Now a small challenge to put it all together. This shady lad that we just found hidden among the local users has his own home folder in the "C:\Users" directory. 
Can you navigate the filesystem and find the hidden treasure inside this pirate's home?

现在来个小挑战，把前面学的知识综合起来用。刚才我们找到的那个藏在本地用户里的神秘家伙，他在 C:\Users 目录下有自己的个人文件夹。你能不能进入文件系统，在这个海盗的家里找到隐藏的宝藏？

答案：THM{p34rlInAsh3ll}

解题过程：

PS C:\Users\captain> set-location C:\Users\p1r4t3

PS C:\Users\p1r4t3> get-childitem

PS C:\Users\p1r4t3> set-location hidden-treasure-chest

PS C:\Users\p1r4t3\hidden-treasure-chest> get-childitem

PS C:\Users\p1r4t3\hidden-treasure-chest> get-content .\big-treasure.txt


## Task7 Real-Time System Analysis
PowerShell 提供了一套强大的实时监控工具，可以查看正在运行的进程、服务状态、网络连接和文件哈希值，这些在**应急响应、威胁狩猎和恶意软件分析**中特别有用。

### 1. 查看运行中的进程 - `Get-Process`
- **作用**：列出当前系统上所有正在运行的进程
- **显示内容**：进程名、CPU使用率、内存占用、进程ID（PID）等
- **相当于**：任务管理器，但更细致
- **用途**：监控系统性能、查找可疑进程（挖矿病毒、后门等）

---

### 2. 查看服务状态 - `Get-Service`
- **作用**：列出系统上所有服务及其当前状态
- **显示内容**：服务名、显示名、状态（Running/Stopped/Paused）
- **用途**：
  - 系统管理员排查服务异常
  - **取证分析人员**寻找系统中被恶意安装的异常服务（攻击者常通过服务实现持久化）

---

### 3. 查看网络连接 - `Get-NetTCPConnection`
- **作用**：显示当前所有的 TCP 网络连接
- **显示内容**：本地地址/端口、远程地址/端口、连接状态（Listening/Established/TimeWait等）
- **用途**：
  - **应急响应**：发现可疑的外连（比如服务器向陌生IP发数据）
  - **恶意软件分析**：查找后门程序建立的C2（命令控制）连接

---

### 4. 生成文件哈希 - `Get-FileHash`
- **作用**：计算文件的哈希值（默认 SHA256）
- **用途**：
  - 验证文件完整性（文件有没有被篡改）
  - 恶意软件分析（比对已知恶意样本的哈希值）

---

### 5. 查看 Alternate Data Streams（ADS） - `Get-Item -Stream *`
- **作用**：查看 NTFS 文件系统上的**备用数据流**
- **什么是ADS**：NTFS 文件系统允许一个文件附带多个隐藏的"数据流"，普通方式看不到，恶意软件常用来藏东西
- **用途**：取证分析时检查文件是否被附加了隐藏数据

---

### 对照表（CMD vs PowerShell）

| 目的 | CMD命令 | PowerShell命令 | 优势 |
|------|---------|----------------|------|
| 查看进程 | `tasklist` | `Get-Process` | 对象化输出，可筛选排序 |
| 查看服务 | `sc query` 或 `net start` | `Get-Service` | 状态一目了然，可管道筛选 |
| 查看网络连接 | `netstat -an` | `Get-NetTCPConnection` | 结构化输出，可按状态/端口筛选 |
| 计算文件哈希 | `certutil -hashfile` | `Get-FileHash` | 语法更简洁 |
| 查看ADS | `dir /r` | `Get-Item -Stream *` | 输出更清晰 |

---

### 在网络安全中的应用

这些命令在**蓝队（防御/取证）**工作中非常常用：

| 场景 | 用什么命令 | 找什么 |
|------|-----------|--------|
| 服务器卡顿/挖矿病毒 | `Get-Process \| Sort-Object CPU -Descending` | 找CPU占用异常的进程 |
| 怀疑被植入后门 | `Get-Service \| Where-Object Status -eq "Running"` | 找不认识的可疑服务 |
| 发现数据外传 | `Get-NetTCPConnection \| Where-Object State -eq "Established"` | 找可疑的外连IP |
| 文件被篡改 | `Get-FileHash -Path .\important.exe` | 比对原始哈希值 |
| 隐藏文件/恶意代码 | `Get-Item -Path .\file.txt -Stream *` | 找附加的隐藏数据流 |

---

### 总结

| 命令 | 用途 |
|------|------|
| `Get-Process` | 看进程（谁在跑） |
| `Get-Service` | 看服务（谁在后台） |
| `Get-NetTCPConnection` | 看网络连接（谁在通信） |
| `Get-FileHash` | 算哈希（文件有没有被改） |
| `Get-Item -Stream *` | 看ADS（有没有隐藏东西） |

### 问题1：
In the previous task, you found a marvellous treasure carefully hidden in the lab machine. What is the hash of the file that contains it?

在上一个任务中，你找到了一个精心隐藏在实验室机器里的奇妙宝藏。包含这个宝藏的文件的哈希值（hash）是什么？

答案：71FC5EC11C2497A32F8F08E61399687D90ABE6E204D2964DF589543A613F3E08

解题过程：

（如果最后的哈希值显示不全，放大窗口后再重新计算哈希值即可）

PS C:\Users\captain> set-location C:\Users\p1r4t3

PS C:\Users\p1r4t3> set-location hidden-treasure-chest

PS C:\Users\p1r4t3\hidden-treasure-chest> get-filehash -path big-treasure.txt

### 问题2：
What property retrieved by default by Get-NetTCPConnection contains information about the process that has started the connection?

Get-NetTCPConnection 默认返回的属性中，哪个属性包含了启动该连接的进程信息？

答案：OwningProcess 

### 问题3：
It's time for another small challenge. Some vital service has been installed on this pirate ship to guarantee that the captain can always navigate safely. But something isn't working as expected, and the captain wonders why. Investigating, they find out the truth, at last: the service has been tampered with! The shady lad from before has modified the service DisplayName to reflect his very own motto, the same that he put in his user description.

With this information and the PowerShell knowledge you have built so far, can you find the service name?


又来一个小挑战。这艘海盗船上安装了一个重要服务，用来确保船长能安全航行。但有个东西没按预期工作，船长想知道为什么。经过调查，他们终于发现了真相：这个服务被篡改了！之前那个神秘家伙把服务的 DisplayName（显示名称）改成了他自己的座右铭——就是他在用户描述里写的那句口号。凭借这个信息和已经掌握的 PowerShell 知识，你能找到这个服务的服务名（Service Name）吗？

答案：p1r4t3-s-compass

解题过程：

- 列出所有服务

PS C:\Users\captain> Get-Service

- 用筛选命令精确查找

PS C:\Users\captain> Get-Service | Where-Object DisplayName -eq "A merry life and a short one."


## Task8 Scripting

脚本就是把一堆命令写进一个文本文件里，让计算机自动按顺序执行，省去手动输入的麻烦。而 `Invoke-Command` 让你能**在远程电脑上运行命令或脚本**，这是系统管理和渗透测试中的核心技能。

---

### 1. 什么是脚本（Scripting）？
- **脚本** = 一个包含多条命令的文本文件（比如 `.ps1` 文件）
- **作用**：让计算机自动执行一系列任务，省时、省力、减少手误
- **比喻**：就像给计算机写了一份"待办清单"，它照着清单自动干活

---

### 2. 脚本在网络安全中的作用

| 角色 | 用 PowerShell 脚本做什么 |
|------|------------------------|
| **蓝队（防御）** | 日志分析、检测异常、提取入侵指标（IOC）、扫描系统找入侵痕迹 |
| **红队（攻击/渗透测试）** | 系统枚举、远程命令执行、编写混淆脚本绕过防御 |
| **系统管理员** | 自动化安全检查、管理配置、远程批量维护 |

> 无论攻防，PowerShell 脚本都是必备技能。

---

### 3. 核心命令：`Invoke-Command`

- **作用**：在**远程计算机**上执行命令或脚本
- **适用人群**：系统管理员、安全工程师、渗透测试人员（也包括攻击者）

---

### 4. `Invoke-Command` 的两种用法（来自帮助示例）

**用法一：执行本地脚本文件（在远程电脑上跑）**
```powershell
Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01
```
- 本地有一个 `test.ps1` 脚本
- 通过 `-FilePath` 指定它
- 脚本会**在远程电脑 `Server01` 上运行**，结果返回本地

**用法二：直接在命令行里写要执行的命令（不需要脚本文件）**
```powershell
Invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture }
```
- `-ScriptBlock { ... }`：把要执行的命令写在花括号里
- `-ComputerName`：指定远程电脑
- `-Credential`：用指定用户的身份登录执行
- 效果就像在远程电脑上直接敲命令一样

---

### 核心知识点

| 概念 | 说明 |
|------|------|
| 脚本文件 | `.ps1` 文件，里面是一条条 PowerShell 命令 |
| `Invoke-Command -FilePath` | 把本地脚本传到远程电脑执行 |
| `Invoke-Command -ScriptBlock` | 直接在远程电脑上执行花括号里的命令 |
| 远程管理 | 不用远程桌面，命令行就能控制其他电脑 |


### 问题1：
What is the syntax to execute the command Get-Service on a remote computer named "RoyalFortune"? Assume you don't need to provide credentials to establish the connection. [for the sake of this question, avoid the use of quotes (" or ') in your answer]

在名为 'RoyalFortune' 的远程计算机上执行 Get-Service 命令的语法是什么？假设你不需要提供凭据（用户名/密码）来建立连接。【为了这道题，回答时不要使用引号】

答案：Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }