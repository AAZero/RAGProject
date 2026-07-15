# RAGProject - 智能客服问答系统

基于 LangChain 和 ChromaDB 构建的检索增强生成（RAG）智能客服系统，支持知识库管理和多轮对话。

## 📋 项目简介

本项目是一个完整的 RAG 应用，结合了阿里云通义千问大模型和向量数据库，能够实现：
- 📚 **知识库管理**：上传文本文件，自动分割、向量化并存储
- 💬 **智能问答**：基于知识库内容提供准确的专业回答
- 🔄 **多轮对话**：支持会话历史记忆，实现上下文连贯对话
- 🔍 **向量检索**：使用语义相似度搜索相关知识片段

## 🏗️ 项目架构

```
RAGProject/
├── app_qa.py                 # Streamlit 问答界面
├── app_file_uploader.py      # Streamlit 文件上传界面
├── rag.py                    # RAG 核心服务（执行链构建）
├── knowledge_base.py         # 知识库管理（文档上传、分割、向量化）
├── vector_stores.py          # 向量存储服务封装
├── file_history_store.py     # 对话历史持久化存储
├── config_data.py            # 项目配置文件
├── data/                     # 示例知识库数据
│   ├── 尺码推荐.txt
│   ├── 洗涤养护.txt
│   └── 颜色选择.txt
├── chroma_db/                # ChromaDB 向量数据库（自动生成）
├── chat_history/             # 对话历史记录（自动生成）
└── md5.text                  # MD5 去重记录文件
```

## 🚀 技术栈

### 核心框架
- **LangChain** (0.3.x)：LLM 应用开发框架
- **Streamlit**：Web 界面快速开发
- **ChromaDB**：向量数据库

### AI 模型
- **阿里云通义千问** (qwen3-max)：聊天模型
- **阿里云嵌入模型** (text-embedding-v4)：文本向量化

### 其他依赖
- `langchain-chroma`：ChromaDB 集成
- `langchain-community`：社区组件
- `langchain-text-splitters`：文本分割器
- `python-dotenv`：环境变量管理

## 📦 安装与配置

### 1. 环境要求
- Python >= 3.13
- 推荐使用 [uv](https://github.com/astral-sh/uv) 作为包管理器

### 2. 安装依赖

```bash
# 进入项目根目录
cd RAGProject

# 使用 uv 安装依赖（推荐）
uv sync

# 或使用 pip
pip install -r requirements.txt
```

### 3. 配置环境变量

创建 `.env` 文件并配置阿里云 API Key：

```env
DASHSCOPE_API_KEY=your_api_key_here
```

> 获取 API Key：访问 [阿里云 DashScope 控制台](https://dashscope.console.aliyun.com/)

### 4. 修改配置（可选）

编辑 `config_data.py` 调整参数：

```python
# ChromaDB 配置
collection_name = "rag"           # 集合名称
persist_directory = "./chroma_db" # 向量库存储路径

# 文本分割配置
chunk_size = 1000       # 文本块大小
chunk_overlap = 100     # 重叠字符数
max_split_char_number = 1000  # 分割阈值

# 检索配置
similarity_threshold = 1  # 返回匹配文档数量

# 模型配置
embedding_model_name = "text-embedding-v4"
chat_model_name = "qwen3-max"
```

## 🎯 使用方法

### 方式一：Web 界面（推荐）

#### 1. 启动知识库管理服务

```bash
streamlit run app_file_uploader.py
```

- 访问 http://localhost:8501
- 上传 TXT 格式的知识库文件
- 系统自动进行 MD5 去重、文本分割、向量化存储

#### 2. 启动智能客服问答

```bash
streamlit run app_qa.py
```

- 访问 http://localhost:8502
- 输入问题，获取基于知识库的智能回答
- 支持多轮对话，自动维护会话历史

### 方式二：命令行测试

```bash
# 测试 RAG 服务
python rag.py

# 测试向量检索
python vector_stores.py

# 测试知识库上传
python knowledge_base.py
```

## 🔧 核心功能说明

### 1. 知识库管理 (`knowledge_base.py`)

**主要特性：**
- ✅ **MD5 去重**：避免重复上传相同内容
- ✅ **智能分割**：使用递归字符分割器，保持语义完整性
- ✅ **元数据记录**：自动添加来源、时间、操作者信息
- ✅ **向量化存储**：调用阿里云嵌入模型生成向量

**工作流程：**
```
上传文本 → MD5校验 → 文本分割 → 向量化 → 存入ChromaDB → 记录MD5
```

### 2. RAG 问答服务 (`rag.py`)

**执行链流程：**
```
用户输入 
  ↓
检索相关文档 (Retriever)
  ↓
格式化文档 (format_document)
  ↓
填充提示词模板 (PromptTemplate + History)
  ↓
调用大模型 (ChatTongyi)
  ↓
解析输出 (StrOutputParser)
  ↓
返回答案
```

**关键组件：**
- `RunnableWithMessageHistory`：管理对话历史
- `MessagesPlaceholder`：在提示词中插入历史记录
- `FileChatMessageHistory`：将对话历史持久化到文件

### 3. 对话历史管理 (`file_history_store.py`)

**功能：**
- 基于 Session ID 隔离不同用户的对话
- 自动序列化/反序列化消息对象
- 文件级别持久化存储（JSON 格式）
- 支持清空历史记录

**存储结构：**
```
chat_history/
└── user_001    # Session ID 作为文件名
    └── [JSON 格式的消息列表]
```

### 4. 向量存储服务 (`vector_stores.py`)

**封装内容：**
- ChromaDB 初始化与连接
- 检索器（Retriever）配置
- 支持语义相似度搜索

## 📊 示例数据

项目包含服装客服场景的示例知识库：

- **尺码推荐.txt**：根据身高体重推荐尺码
- **洗涤养护.txt**：衣物洗涤和保养建议
- **颜色选择.txt**：颜色搭配和选择指导

## ⚠️ 注意事项

### 已知问题

1. **元数据为空问题**
   - 原因：ChromaDB 在某些版本中元数据保存异常
   - 解决：确保使用 `metadatas=` 参数（复数形式）
   - 验证：运行 `python vector_stores.py` 检查检索结果

2. **LangChain 版本兼容性**
   - 建议使用 `langchain>=0.3.0,<1.0.0`
   - 避免使用 1.x 测试版本（API 不稳定）

3. **弃用警告**
   - `RunnableWithMessageHistory` 已被标记为弃用
   - 未来可迁移到 LangGraph 的内置持久化方案
   - 当前版本仍可正常使用

### 性能优化建议

1. **大批量文档**：考虑异步处理和批量上传
2. **检索精度**：调整 `similarity_threshold` 和 `chunk_size`
3. **响应速度**：启用流式输出（已在 `app_qa.py` 中实现）

## 🔍 调试技巧

### 查看提示词内容

`rag.py` 中的 `print_prompt` 函数会打印完整的提示词：

```
====================
[完整提示词内容]
====================
```

### 检查向量库内容

```python
from vector_stores import VectorStoreService
from langchain_community.embeddings import DashScopeEmbeddings

retriever = VectorStoreService(
    DashScopeEmbeddings(model="text-embedding-v4")
).get_retriever()

docs = retriever.invoke("你的问题")
for doc in docs:
    print(f"内容: {doc.page_content}")
    print(f"元数据: {doc.metadata}")
```

### 重置向量库

```bash
# 删除向量数据库和 MD5 记录
rm -rf chroma_db
rm md5.text

# 重新上传文件
streamlit run app_file_uploader.py
```

## 📝 开发计划

- [ ] 支持更多文件格式（PDF、Word、Markdown）
- [ ] 添加知识库管理界面（查看、删除、更新）
- [ ] 实现多用户权限管理
- [ ] 集成更多向量数据库选项
- [ ] 添加回答溯源（显示参考文档）
- [ ] 迁移到 LangGraph（替代弃用的 API）

## 📄 许可证

本项目仅用于学习和研究目的。

## 🙏 致谢

- LangChain 团队提供的优秀框架
- 阿里云通义千问大模型
- ChromaDB 向量数据库

---

**有问题或建议？欢迎反馈！** 🎉
