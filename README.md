# CLI Proxy (Codex API Proxy) Troubleshooting Guide

排查基于 CLI Proxy API 的 Codex OAuth / OpenAI-compatible 代理问题。

Published on ClawHub: https://clawhub.ai/17329971/cli-proxy-troubleshooting

## 适用场景

- API 报 `unknown provider for model`
- 模型列表中缺少预期模型
- codex-api-key / auth-dir 配置不生效
- CLI Proxy 启动正常但客户端无法完成实际调用

## 架构概述

```
config.yaml / auth-dir → reloadClients → snapshotCoreAuths
 → refreshAuthState → dispatchAuthUpdates → applyCoreAuthAddOrUpdate
 → registerModelsForAuth → 模型注册表（全局单例）
```

请求处理链路：
```
HTTP → ChatCompletions handler → getRequestDetails(modelName)
 → GetProviderName(baseModel) → GetModelProviders(modelName)
 → AuthManager.Execute(providers, req) → Codex executor → ChatGPT
```

## 常见问题

### "unknown provider for model" 报错

- "unknown provider for model gpt-5.4" → 模型名正确解析，但认证未注册 → 检查认证文件
- "unknown provider for model"（无模型名） → 请求体被破坏 → 检查请求编码

### PowerShell + curl 编码问题

PowerShell 会对 -d 参数中的 JSON 做转义，导致请求体损坏。

修复方法：用文件方式
```bash
echo '{"model":"gpt-5.4","messages":[...]}' > body.json
curl -d @body.json http://localhost:8317/v1/chat/completions ...
```

## 认证类型与模型映射

| 认证类型 | 注册的模型 |
|----------|-----------|
| Codex Free | gpt-5.4, gpt-5.4-mini, gpt-5.3-codex, gpt-5.2 |
| Codex Pro | Free + gpt-5.3-codex-spark |
| OpenAI API Key | gpt-4o, gpt-4o-mini |

## License

MIT-0
