my-security-knowledge-base/      # 你的仓库名
│
├── README.md                    # 仓库首页，你的学习目标和索引
├── HOW_TO_USE.md                # 你的笔记规范（如何记、如何更新）
│
├── 01_Learning_Paths/           # 按平台/课程组织的原始学习笔记
│   ├── TryHackMe/
│   │   ├── Pre-Security/
│   │   │   ├── Week1_Networking_Basics.md
│   │   │   └── ... 
│   │   ├── Cyber_Security_101/
│   │   │   ├── 01_Introduction.md
│   │   │   └── ...
│   │   └── Jr_Penetration_Tester/ 
│   ├── HackTheBox/
│   ├── Books/
│   └── Courses/
│
├── 02_Knowledge_Graph/          # **核心**：按主题重构的永久笔记
│   ├── 01_Concepts/             # 核心概念
│   │   ├── OSI_Model.md
│   │   ├── CIA_Triad.md
│   │   └── Threat_Modeling.md
│   ├── 02_Domains/              # 安全领域
│   │   ├── Network_Security/
│   │   ├── Web_Security/
│   │   └── Cryptography/
│   ├── 03_Tools/                # 工具库 (每个工具一个文件)
│   │   ├── Nmap.md
│   │   ├── Burp_Suite.md
│   │   └── John_the_Ripper.md
│   └── 04_Procedures/           # 标准操作流程
│       ├── Penetration_Testing_Phases.md
│       └── Incident_Response_Steps.md
│
├── 03_Projects_Labs/            # 实战记录
│   ├── TryHackMe_Rooms/
│   │   ├── [Easy]_Basic_Pentesting.md
│   │   └── [Medium]_Lazy_Admin.md
│   ├── HTB_Machines/
│   └── VulnHub_VMs/
│
├── 04_Assets/                   # 非文本资源
│   ├── cheatsheets/             # 速查表 (PDF/图片)
│   ├── diagrams/                # 自己画的网络拓扑图等
│   └── scripts/                 # **这里开始有代码了**
│       ├── port_scanner.py
│       └── log_parser.sh
│
├── 05_Archive/                  # 过时但可能有参考价值的资料
└── .gitignore                   # 忽略不必要的文件



针对你的知识库的实操建议
为了让你的 my-security-knowledge-base 保持高度一致和可维护，建议采用以下硬性规则：

所有文件夹名：统一使用蛇形命名法。

好：01_learning_paths, 02_knowledge_graph

避免：01-Learning-Paths (kebab-case在文件夹中也可，但蛇形更统一)

禁止：01 Learning Paths (空格)

所有Markdown笔记文件名：统一使用蛇形命名法。

好：osi_model.md, buffer_overflow.md

特别好：2024-05-20_tryhackme_nmap_advanced.md (结合日期)

禁止：BufferOverflow.md (驼峰，在命令行中可能大小写敏感导致问题)

GitHub仓库名：使用短横线命名法。你已经做对了 (my-security-knowledge-base)。

特殊情况处理：

日期前缀：用连字符，如 2024-05-20_，这是国际标准 (ISO 8601)，能自动按时间排序。

难度/标签前缀：用方括号和下划线，如 [Easy]_、[Web]_，非常醒目且便于筛选。

专有名词/缩写：保持原样大写，如 OSI_Model.md、CIA_Triad.md。



这是一个非常细节且重要的问题，直接影响仓库的整洁度和专业性。在编程和知识管理领域，通常遵循以下非强制但高度推荐的约定：

📝 文件/文件夹命名通用约定
场景	推荐格式	示例	理由与说明
大部分情况
（尤其是代码文件、配置文件）	蛇形命名法
(snake_case)	network_scanning.md
my_script.py
config_file.yaml	最通用、兼容性最好。几乎所有操作系统、编程语言、工具都无缝支持。文件名中空格是“万恶之源”，绝对避免。
项目名、仓库名	短横线命名法
(kebab-case)	my-security-notes
awesome-pentest-tools	已成为URL和仓库名的默认标准。GitHub、npm等平台自动将其用于URL路径，看起来更清晰。在文件夹名中也可用，但蛇形更一致。
需要单词自然连接
（如课程、书籍标题）	保留原空格或使用蛇形	Cyber Security 101.md (不推荐)
Cyber_Security_101.md (推荐)	原标题有空格，直接保留可能导致命令行处理麻烦。强烈建议转为蛇形，除非你确定只在图形界面操作。
类名、构造函数
（仅适用于代码）	驼峰命名法
(CamelCase)	PortScanner
LogParser



```bash
# 初始化本地 Git 仓库
git init

# 将所有文件添加到暂存区
git add .

# 提交更改
git commit -m "初始提交： 创建网络安全知识库基本结构"

# 这条命令将本地的Git仓库与远程的GitHub仓库关联起来
# 并给这个远程仓库起了个名字叫 origin（这是惯例）。
git remote add origin

# 推送到远程GitHub仓库
git push -u origin master

# 刷新你的GitHub仓库页面，应该能看到所有文件和文件夹都已出现。
# 后续日常更新：当你学习了新内容，在对应文件夹添加或修改了笔记后，只需要重复以下三步即可同步到云端：

git add .
git commit -m "更新：完成TryHackMe XX房间笔记"
git push
```