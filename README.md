Fin-Report Agent Pro 📊
企业级多 Agent 深度行业研报自动化生成引擎

📌 项目简介
面向金融分析师的自动化研报生成工具。系统打破了传统 RAG（检索增强生成）的单点局限，引入 ReAct 框架，让多个 Agent 模拟真实投研团队的 SOP 进行异步协作。将数十页财报与实时研报的分析周期从“周”压缩至“小时”。

🛠️ 技术栈
AI 引擎: OpenAI GPT-4 API / LangGraph

向量数据库: Milvus / Pinecone

后端架构: FastAPI

前端 UI: React + TailwindCSS (部署于 Vercel)

⚙️ 核心特性
长链推理 (CoT): 自动拆解行业分析要素（PEST分析、波特五力）。

信息防伪与对抗: 内置 Critic Agent 对生成逻辑进行多轮红蓝博弈，大幅压制大模型幻觉。

多模态输出: 自动生成带结构化图表的 Markdown 和 PDF 报告。
