# HSK 智能教学助手 v2.0

## 安装
- 进入 `week15_部署` 目录
- `pip install streamlit python-dotenv`
- 本地运行需 Ollama 且已拉取模型 `qwen2.5:0.5b` 与 `nomic-embed-text`
- 云端运行需在 `.env` 中配置 API Key（如 `DASHSCOPE_API_KEY`）

## 启动
- `cd week15_部署`
- `streamlit run app.py`
- 浏览器打开 `http://localhost:8501`（端口冲突可加 `--server.port 8502`）

## 已知限制
- Windows 下本地 Ollama 可能与显卡驱动冲突，建议设 `OLLAMA_NO_CUDA=1` 强制 CPU。
- 本地 0.5B 模型生成能力有限、准确性不足，完整教案和高质量批改建议优先切云端 API。
- HSK 查词仅读取本地 `data/生词表.csv` 中已有的词，输入表外词汇会返回“未找到”，需扩充词表才能支持更多词。
- 测试素材均为自编/脱敏，真实学生数据不得上传第三方 API。

## 演示视频
- 链接：https://pan.baidu.com/s/1EHn4x9i_lMHJ1R-9FfvHgQ?pwd=x3ep
- 提取码：x3ep
- 文件：演示视频原画质版.mp4
