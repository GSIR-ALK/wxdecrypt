# EchoTrace 微信聊天记录导出工具 · 构建包归档

> 本仓库仅存放一个归档文件，**不包含任何真实聊天记录、数据库文件或个人隐私数据**。

## 内容说明

`微信聊天记录导出.rar` 是开源项目 [EchoTrace](https://github.com/ycccccccy/echotrace) 的 Windows 构建产物与文档集合。该工具用于解密并导出**本人微信 PC 端的本地聊天记录**，在本地离线查看，或生成年度分析报告。

压缩包内结构：

| 目录 | 内容 |
|---|---|
| `echotrace-builds/` | Flutter Windows 应用及运行时（exe、DLL、HarmonyOS 字体、jieba 词典等） |
| `echotrace-main/` | 项目文档、LICENSE、README、微信 PC 端数据库机制研究报告 |

其中 `wx_key.dll`、`go_decrypt.dll`、`WCDB.dll`、`silk_v3_decoder.exe` 为读取与解码本地微信数据库所需的组件。

## 归档信息

| 项 | 值 |
|---|---|
| 格式 | RAR5（未加密，完整性校验通过） |
| 压缩大小 | 58,867,210 字节（56.1 MiB） |
| 解压后 | 129,221,348 字节，48 个文件 / 16 个目录 |
| SHA-256 | `b095dde18f621dec2b0f2311ad362a92c11b006ed7d4f9e22eef774450502150` |

## 许可与署名

上游项目 EchoTrace 采用 **MIT License**，Copyright (c) 2025 EchoTrace。依据 MIT 条款要求，`LICENSE` 原文已随本仓库一并保留。

- 上游仓库：<https://github.com/ycccccccy/echotrace>
- 上游项目已停止维护

## 使用边界

- 本归档仅包含程序与文档，不含任何聊天数据、账号凭证或密钥。
- 工具应仅用于导出**用户本人**的本地数据，并遵守适用法律法规与平台条款，不得用于访问他人数据或侵犯他人隐私。
- 归档文件为二进制资源，超过 GitHub 50 MB 提示阈值但低于 100 MB 硬限制，可直接通过 Git 推送。
