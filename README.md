# Cairn 发布版

这是 Cairn 的发布专用仓库，只放安装包和自动更新清单，不含源码。

## 下载安装

- 最新发布页：https://github.com/Yukihana1126/local-agent-releases/releases/latest
- 直接安装（Windows 11 家庭版可用）：
  https://github.com/Yukihana1126/local-agent-releases/releases/download/v0.2.1/LocalAgentRelease_0.2.0_x64-setup.exe
- 国内直连慢/断流时走镜像（同一文件，sha256 已核对）：
  https://gh-proxy.com/https://github.com/Yukihana1126/local-agent-releases/releases/download/v0.2.1/LocalAgentRelease_0.2.0_x64-setup.exe

安装后：

1. 打开「Cairn · 发布版」。
2. 左上角点「＋ 添加端点」，填本机端口或 OpenAI 兼容 Base URL；需要时填 API Key。
3. 之后启动应用会自动检查 GitHub 更新；设置 →「软件更新」里也可手动检查/安装。

## 自动更新

- 更新源：`latest.json`（本仓库 Release 资产）。
- 更新包使用 Tauri 签名校验；签名私钥只保存在发布者本机。
- 若启动时检查失败（网络/离线），应用会静默跳过，不影响使用。

## 版本

- v0.2.2：更名 Cairn，
  新增本地 RAG 知识库接入（设置项默认关闭），
  search_docs 工具按需注册，地址可配置，
  失败/超时/版本不匹配全部降级，不打断对话，
- v0.2.1：发布版默认端点/工作区留空，支持原生文件夹选择；新增顶部浅色/深色主题平滑切换；自定义端点/端口/API Key；Tauri 自动更新。
- v0.2.0：首个发布版基线。
