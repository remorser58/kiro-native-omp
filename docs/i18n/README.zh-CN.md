# Kiro Native for OMP — 简体中文

[English](../../README.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **简体中文**

Kiro Native for OMP是将Kiro流式API接入Oh My Pi的TypeScript提供商扩展，支持AWS Builder ID设备登录和模型列表获取。

> 本页是项目概览与入门导航，并非README的完整翻译。详细步骤和最新限制请以原文为准。

此仓库是 [dbc-hbin/kiro-native-omp](https://github.com/dbc-hbin/kiro-native-omp) 的分支，保留原作者、贡献者和许可证说明。

## 主要功能

- 由index.ts向OMP注册kiro-native提供商。
- 通过AWS eventstream的GenerateAssistantResponse处理流式响应。
- 包含离线模型列表，并在登录后获取和缓存可用模型。

## 如何开始

1. 在可使用OMP的环境中获取仓库，并阅读[安装说明](../../README.md#install)。
2. 按README运行 `bun install` 并注册扩展目录，或使用 `omp -e "$PWD/index.ts"` 指定扩展。
3. 通过 `omp login kiro-native` 登录，再用 `omp models refresh kiro-native` 更新可用模型列表。

## 环境与限制

它不是独立的编码代理，需要OMP作为扩展宿主。身份验证和可用模型取决于Kiro账户。

Kiro报告额度，但输出token数量由本地估算。输入和缓存token保持为0，因此缓存命中率不是准确指标。当前快照没有LICENSE文件。

## 常见问题

### 需要再获取另一份核心实现吗？

README说明扩展本身是自包含的，由index.ts注册提供商；运行时仍需OMP宿主。

### token使用量是精确测量值吗？

不是。输出token由OMP分词器估算，输入和缓存token并未被报告。

## 相关文档

- [英文安装和登录说明](../../README.md)
- [提供商注册代码](../../index.ts)
- [开发依赖](../../package.json)
