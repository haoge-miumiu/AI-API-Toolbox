# AI-API-Toolbox

A free and open-source toolkit for managing AI API providers, model configurations, and API connections.

免费开源的 AI API 配置管理工具：把不同服务商的接口地址、模型和 API Key 放在一个地方管理，随时切换、测试和迁移。安卓手机浏览器也能用，零服务器费用。

## 功能（V1.0）

- **服务商管理**：内置 OpenAI、DeepSeek、硅基流动、OpenRouter、智谱 AI 预设，也支持任意 OpenAI 兼容接口
- **API Key 管理**：添加、修改、删除、切换当前配置，Key 默认打码显示
- **模型管理**：模型名称、接口地址、温度（Temperature）、最大输出（Max Tokens）、备注
- **连接测试**：从浏览器直接请求服务商 `/models` 接口，验证 Key 是否有效、模型名是否存在
- **配置导入导出**：JSON 文件迁移配置；默认导出不带 Key，勾选后才包含
- **安全保护**：没有服务器，数据只保存在用户自己的浏览器（localStorage）；Key 不上传 GitHub、不进日志、复制配置时不带真 Key

## 使用方法

直接打开 `index.html` 即可使用，不需要安装、不需要构建。

启用 GitHub Pages 后，也可以通过网页地址在手机上打开：仓库 **Settings → Pages → Branch 选择 `main` / `(root)` → Save**。

## 安全提醒

- 浏览器本地保存不是保险箱，不要在公用设备上保存 API Key
- 含 Key 的导出文件等同于密码，不要发给别人或传到公开网盘
- 怀疑 Key 泄露时，立刻去服务商后台删除并重新生成
- 本仓库永远不要提交真实 Key、`.env` 文件或个人隐私

## 技术路线

- 前端：HTML + CSS + JavaScript（单文件，零依赖）
- 部署：GitHub Pages 或任意静态托管
- 数据：用户浏览器 localStorage
- 费用：零服务器费用

## License

MIT
