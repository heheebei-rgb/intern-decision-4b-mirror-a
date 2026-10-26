# Intern-Decision-4B 权重镜像 Part A（GitHub 源码包分发）

[internlm/Intern-Decision-4B](https://github.com/internlm/Intern-Decision)（多模态结构化决策模型，apache-2.0，Qwen3.5-4B 底座）权重的分块镜像。**需与 Part B 仓库一起下载才完整。**

## 下载与重建
1. Part A、Part B 两个仓库各自 **Code → Download ZIP**，分别解压到各自的子目录
2. 在本目录执行 `python3 merge_and_verify.py`（重建本仓库的语言分片 + 校验 index/config）
3. 在 Part B 目录同样执行 merge
4. 把两个目录重建出的全部文件合并到同一文件夹，即可用 transformers 加载（index.json + tokenizer 都齐）
