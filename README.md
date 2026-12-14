# 思远的 AI 应用作品集

26 届毕业生，现做新媒体运营与 B 端销售，正在系统学习 Python 与大模型应用开发。以下项目均独立开发，三个已上线可公开体验。如打开显示休眠，点唤醒稍等约 1 分钟即可。

## 项目 5：吉拍智能体（智能体 + RAG + 工具调用）⭐ 主推

- 在线体验：https://jipai-agent-8queempfp79mwearpis5dc.streamlit.app
- 代码仓库：https://github.com/xuexiongfeng/jipai-agent
- 一句话：客户一句话进来，AI 自己判断该查知识库、查价格还是记线索，连续做完再统一回答。
- 怎么做到的：大模型负责选工具，Python 代码负责真执行（查价格 / 记线索 / 查知识库），每轮结果记进 history 再问还剩什么，最多 4 轮防死循环；知识库用 TF-IDF 向量检索找相关块，再让模型基于原文回答，查不到就说不知道、不乱承诺。
- 技术：Python、Streamlit、DeepSeek API、scikit-learn（TF-IDF）

## 项目 4：RAG 知识库问答

- 状态：本地完成，上传文档网页版，暂无公开链接
- 一句话：上传文档后提问，系统先检索相关段落，再让模型只根据段落回答。
- 关键点：关键词检索到 TF-IDF 向量检索；相似度阈值调优；embedding 负责理解意思，向量库只负责存和找。
- 技术：Python、Streamlit、scikit-learn、DeepSeek API

## 项目 2：头条改写助手

- 在线体验：https://xuexiongfeng-toutiao-rewriter-app2-molht3.streamlit.app
- 代码仓库：https://github.com/xuexiongfeng/toutiao-rewriter
- 一句话：输入选题，生成标题、改写提纲和封面建议。
- 技术：Python、Streamlit、DeepSeek API

## 项目 1：头条选题打分器

- 在线体验：https://toutiao-scorer-ipedbcqhnityvek5p4uouf.streamlit.app
- 代码仓库：https://github.com/xuexiongfeng/toutiao-scorer
- 一句话：给选题打分并说明理由，写之前先筛掉大概率没流量的题。
- 技术：Python、Streamlit、DeepSeek API
