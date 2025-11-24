# fp
脂肪胰机器学习预测研究 - 代码复现指南
本代码库包含用于《Development and Validation of a Stacking Ensemble Machine Learning Model...》论文的完整分析流程。
环境要求
建议使用 Python 3.8+。安装依赖：
code
Bash
pip install -r requirements.txt
数据准备
将您的原始脱敏数据命名为 processed_medical_data.csv 并放入 data/ 文件夹。
运行全流程
直接运行主控制脚本，它将按顺序执行特征工程、模型筛选和深度评估：
code
Bash
python run_pipeline.py
输出结果
所有结果将生成在 output/ 目录中，包括：
HTML 报告: Analysis_Report.html, Modeling_Report.html, Final_Optimization_Report.html
矢量图表: 所有 .svg 格式的高清图表。
模型文件: 训练好的 .pkl 模型文件。
