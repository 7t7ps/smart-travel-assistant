# 智能旅行助手 (Smart Travel Assistant)
一个基于 LLM（大语言模型）+ 工具调用的智能旅行助手，可查询指定城市实时天气，并根据天气推荐适配的旅游景点。

## 功能特性
- ? 实时天气查询：调用 wttr.in API 获取城市精准天气（温度、天气状况）；
- ?? 智能景点推荐：基于 Tavily Search API，结合城市+天气维度推荐景点；
- ? LLM 驱动决策：通过兼容 OpenAI 接口的大模型自动规划执行步骤（先查天气→再推景点）；
- ?? 可扩展：支持替换不同 OpenAI 兼容的 LLM 服务（如智谱、通义、OpenAI 官方等）。

## 环境要求
- Python 3.8+
- 网络可访问：wttr.in、Tavily API、所选 LLM 的 API 接口

## 快速开始

### 1. 克隆项目
```bash
git clone https://github.com/你的用户名/你的仓库名.git
cd 你的仓库名