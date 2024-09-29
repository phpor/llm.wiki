## 启动大模型的几种姿势：
1. [ollama](https://ollama.com/)
1. [llamafile](https://github.com/Mozilla-Ocho/llamafile) 一个可执行文件，指定模型就能启动一个httpserver
  * 相关参考： https://modelscope.cn/models/bingal/llamafile-models
  * https://zhuanlan.zhihu.com/p/681096938

## 大模型客户端
1. [anythingllm](https://anythingllm.com/)  可以导入外部知识库 参考： 
 * [搭建私人AI知识库AnythingLLM](https://post.smzdm.com/p/arr2z087/)
 * [AnythingLLM：打造专属于你的私人ChatGPT来了~](https://mp.weixin.qq.com/s?__biz=Mzk0MDI3MTE0MQ==&mid=2247500641&idx=2&sn=0b0414d3db2160d21a9fedcbf76ba53e&chksm=c34c6e7366de81fc4f469fafdb06f5b2c35d574432a0b74025742c41593639c46f4fb06361c1&scene=27)
 * 内置 embedding模型和向量存储
1. [gpt4all](https://gpt4all.io/) 可以导入外部知识库
1. [chatbox](https://chatboxai.app/) 不支持外部数据库，可以直接在线使用,(注意本地模型地址如果不是https可能不行，另外ollama也需要设置 export OLLAMA_ORIGINS=*
1. [fastgpt](https://fastgpt.cn/zh) 基于 LLM 大模型的开源 AI 知识库构建平台。提供了开箱即用的数据处理、模型调用、RAG 检索、可视化 AI 工作流编排等能力，帮助您轻松构建复杂的 AI 应用。
1. [open-webui](https://github.com/open-webui/open-webui)