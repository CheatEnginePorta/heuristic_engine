# 🧠 启发者 (Heuristic Engine)

> 别让AI只回答你的问题，让它用你的笔记启发你。

[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Termux Ready](https://img.shields.io/badge/Termux-Ready-brightgreen.svg)](https://termux.com/)

---

## 📖 这是什么

**启发者** 是一个反RAG的AI思维工具。

传统的RAG（检索增强生成）会找**最相关**的笔记来回答问题，结果往往是把你已经知道的东西包装一下还给你——**过度拟合**。

启发者反其道而行之：
1. 从你的笔记库里**随机**抽取一段内容（约10KB）
2. 不管它和问题有没有关系
3. 强迫AI用这段**不相关**的素材作为"跳板"，给你**意想不到**的答案

这就是 **"抛砖引玉"**——用随机性打破思维定式，让AI成为你的灵感催化剂，而不是答案复印机。

---

## ✨ 核心特性

- 🎲 **真正的随机采样** - 每次从笔记库中随机抽取，永不重复
- 🚫 **智能文件夹屏蔽** - 排除归档、模板、备份等干扰目录
- 🔌 **纯HTTP调用** - 不依赖OpenAI SDK，兼容任意API（DeepSeek、SiliconFlow、OpenAI等）
- 📱 **Termux原生支持** - 手机端也能跑，随时随地激发灵感
- 💾 **自动保存对话** - 每次启发结果自动存档为Markdown
- ⚙️ **全配置驱动** - 所有参数集中在 `config.py`，改配置不动代码

---

## 🎯 适用场景

| 场景 | 说明 |
|------|------|
| 💡 创意卡壳 | 写文章、做方案、想点子时，用随机笔记刺激灵感 |
| 🧩 跨界思考 | 把物理学笔记丢给管理学问题，产生意外关联 |
| 📝 知识串连 | 让自己的碎片化笔记产生"化学反应" |
| 🎨 写作辅助 | 用不相干的素材作为隐喻和类比来源 |
| 🧘 思维训练 | 练习在不同知识领域之间建立弱连接 |

---

## 🚀 快速开始

### 环境要求

- Python 3.8+
- `requests` 库

### 1. 克隆项目

```bash
git clone https://github.com/你的用户名/heuristic-engine.git
cd heuristic-engine
```

### 2. 安装依赖

```bash
pip install requests
```

### 3. 配置API

编辑 `config.py`，填入你的API信息：

```python
API_KEY = "sk-你的Key"
API_URL = "https://api.deepseek.com/v1/chat/completions"
MODEL_NAME = "deepseek-chat"
```

### 4. 设置笔记目录

同样在 `config.py` 中：

```python
NOTE_ROOT = Path("/path/to/your/notes")  # 你的笔记文件夹
OUTPUT_DIR = NOTE_ROOT / "copilot" / "conversations"  # 输出目录
EXCLUDE_DIRS = {"archive", "template", ".git"}  # 排除的文件夹
```

### 5. 运行

```bash
python main.py
```

输入你的问题，享受惊喜吧！

---

## 📁 项目结构

```
heuristic-engine/
├── config.py          # 所有配置（API、路径、参数、Prompt）
├── engine.py          # 核心引擎（文件扫描、随机采样、AI调用）
├── main.py            # 主程序入口
├── test_api.py        # API连通性测试
├── run.sh             # 启动脚本（可选）
└── README.md          # 项目文档
```

---

## ⚙️ 配置详解

`config.py` 是你唯一需要修改的文件：

```python
class Config:
    # ---------- API ----------
    API_KEY = "sk-xxx"                      # API密钥
    API_URL = "https://api.deepseek.com/v1/chat/completions"
    MODEL_NAME = "deepseek-chat"
    
    # ---------- 请求参数 ----------
    TEMPERATURE = 1.2                       # 越高越发散
    MAX_TOKENS = 2500                       # 输出最大长度
    TIMEOUT = 60                            # 请求超时
    
    # ---------- 路径 ----------
    NOTE_ROOT = Path("/path/to/notes")
    OUTPUT_DIR = NOTE_ROOT / "copilot" / "conversations"
    EXCLUDE_DIRS = {"archive", "template", ".git"}
    
    # ---------- 采样 ----------
    SAMPLE_BYTES = 10 * 1024                # 每次采样约10KB
    SUPPORTED_EXTS = ['.md', '.txt', '.log']
    
    # ---------- Prompt ----------
    SYSTEM_PROMPT = """你的自定义系统提示词..."""
    
    # ---------- 控制 ----------
    RANDOM_SEED = None                      # 填整数可复现结果
    DEBUG = False
    AUTO_SAVE = True
```

---

## 🎨 自定义提示词

`SYSTEM_PROMPT` 决定了AI的回答风格。你可以改成：

**禅宗大师风格**：
```
你是一位禅宗大师，用公案和隐喻来启发思考...
```

**毒舌评论家风格**：
```
你是一位毒舌评论家，用犀利的反问戳破思维盲区...
```

**科幻作家风格**：
```
你是一位科幻作家，用未来视角和极端假设来拓展可能性...
```

---

## 📱 Termux 手机端

本项目特别适配 Termux：

```bash
# 安装Termux后
pkg install python
pip install requests
termux-setup-storage  # 授权存储权限

# 克隆项目
cd /storage/emulated/0/Documents/project/
git clone https://github.com/你的用户名/heuristic-engine.git

# 修改 config.py 中的路径
NOTE_ROOT = Path("/storage/emulated/0/Documents/note")

# 运行
python main.py
```

---

## 🔧 API兼容性

支持所有 OpenAI 格式的 API 接口：

| 服务商 | API_URL | MODEL_NAME |
|--------|---------|------------|
| DeepSeek | `https://api.deepseek.com/v1/chat/completions` | `deepseek-chat` |
| SiliconFlow | `https://api.siliconflow.cn/v1/chat/completions` | `deepseek-ai/DeepSeek-V3` |
| OpenAI | `https://api.openai.com/v1/chat/completions` | `gpt-4` |
| 智谱GLM | `https://open.bigmodel.cn/api/paas/v4/chat/completions` | `glm-4` |
| 通义千问 | `https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation` | `qwen-max` |

> 注意：通义千问的请求格式略有不同，如需适配请参考官方文档。

---

## 🤔 工作原理

```
用户问题 + 随机笔记片段
        ↓
   [AI 发酵引擎]
        ↓
  打破常规的答案
```

1. **随机采样**：从笔记库中随机抽取一个文件，截取约10KB内容
2. **强制关联**：将"用户问题"和"随机素材"一起丢给AI
3. **提示词引导**：要求AI从素材中提取"结构、隐喻、矛盾点"
4. **输出启发**：生成至少3个打破常规的解决思路

---

## 📄 输出示例

每次对话会自动保存到 `OUTPUT_DIR`，格式为 `heuristic_时间戳.md`：

```markdown
# 启发者对话记录
生成时间：2026-07-11 14:30:25
模型：deepseek-chat

## 用户问题
团队沟通效率低，互相推诿怎么办？

## 启发来源
量子物理隐喻.md

## 启发结果
## 思路一：引入"观察者效应"
...（具体内容）

## 思路二：量子纠缠式透明化
...（具体内容）

## 思路三：测不准原理的逆向应用
...（具体内容）
```

---

## 🛠️ 开发计划

- [ ] 支持多轮对话（保留历史上下文）
- [ ] 支持批处理模式（批量处理多个问题）
- [ ] 支持权重随机（按文件大小或修改时间加权）
- [ ] Web界面（可选）
- [ ] 语义去重（避免抽取与问题过于相关的内容）

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果你有好的提示词模板，也欢迎分享到 `prompts/` 目录。

---

## 📜 许可证

MIT License

---

## 🙏 致谢

灵感来源于认知心理学中的**孵化效应**和**远距离联想理论**。

> "不相关的信息是最好的催化剂。"
> —— 某位不知名的思考者

---

## 📬 联系

- Issue: [GitHub Issues](https://github.com/你的用户名/heuristic-engine/issues)
- 讨论: [GitHub Discussions](https://github.com/你的用户名/heuristic-engine/discussions)

---

**现在开始，让AI用你的笔记启发你。** 🧠✨
```

---

## 另外建议加的文件

### `.gitignore`

```bash
nano .gitignore
```

```
# Python
__pycache__/
*.pyc
*.pyo

# Config (如果你不想把API Key传上去)
config.py

# 但如果你想保留模板，可以提交 config.example.py
# 让用户自己 cp config.example.py config.py

# Output
copilot-conversations/
*.log

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

### `config.example.py`

```bash
cp config.py config.example.py
```

然后修改 `config.example.py`，把 API Key 清空：

```python
API_KEY = "sk-你的Key"  # 改成这个占位符
```

这样别人克隆后直接 `cp config.example.py config.py` 就能用。

---

## 提交到 GitHub

```bash
# 初始化仓库
git init

# 添加文件
git add .
git rm --cached config.py  # 如果不想上传config.py
echo "config.py" >> .gitignore

# 第一次提交
git commit -m "feat: 启发者 v1.0 首次发布"
