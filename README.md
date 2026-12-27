# AI-API-Toolbox

免费、开源的 AI API 配置管理工具。  
A free and open-source tool for managing AI API configurations.

[在线体验 / Live Demo](https://haoge-miumiu.github.io/AI-API-Toolbox/) · [GitHub 仓库 / Repository](https://github.com/haoge-miumiu/AI-API-Toolbox)

## 项目简介 | About

AI-API-Toolbox 把不同 AI 服务商的接口地址、模型、参数和 API Key 放在一个地方管理，方便新增、切换、测试和迁移配置。它是单文件 HTML 应用，不需要安装或构建，也不需要自己的服务器；配置保存在当前浏览器的本地存储中。

AI-API-Toolbox helps you manage API base URLs, models, parameters, and API keys from different AI providers in one place. It is a single-file HTML app that requires no installation, build step, or dedicated server. Configurations are stored in the current browser's local storage.

本工具免费、开源；各 AI 服务商的 API 调用可能单独收费，额度、价格和计费规则以服务商为准。  
This tool is free and open source. API usage may be billed separately by each provider; quotas, pricing, and billing rules are determined by the provider.

## 核心功能 | Features

- **服务商预设 / Provider presets**：内置 OpenAI、DeepSeek、硅基流动 SiliconFlow、OpenRouter 和智谱 AI 预设；也可以添加自定义的 OpenAI 兼容接口。  
  Includes presets for OpenAI, DeepSeek, SiliconFlow, OpenRouter, and Zhipu AI, plus custom OpenAI-compatible endpoints.
- **配置管理 / Configuration management**：新增、编辑、删除配置，并可将一套配置设为当前使用。  
  Create, edit, and delete configurations, and mark one configuration as active.
- **搜索 / Search**：按配置名称、服务商、模型或接口地址搜索。  
  Search by configuration name, provider, model, or base URL.
- **模型与参数 / Models and parameters**：保存模型名称、接口地址、Temperature、Max Tokens 和备注。  
  Store the model name, base URL, temperature, max tokens, and notes.
- **API Key 显示控制 / API key visibility**：Key 默认打码显示；显示完整 Key 后 15 秒自动隐藏，切换配置、关闭相关弹窗或删除配置时也会立即隐藏。复制配置时只复制打码后的 Key。  
  API keys are masked by default. A revealed key is hidden automatically after 15 seconds, and also immediately when switching configurations, closing related dialogs, or deleting a configuration. Copied configurations contain only a masked key.
- **连接测试 / Connection test**：首次测试某条配置的某个接口前，会展示目标域名和完整请求地址并要求确认；取消时不会发送请求。确认后，浏览器直接请求所填接口的 `/models` 路径，并报告连接结果；如果服务商返回模型列表，还会检查所填模型名是否在列表中。  
  Before the first connection test for a configuration and endpoint, the tool shows the target domain and full request URL and asks for confirmation. Cancelling sends no request. After confirmation, the browser requests the configured endpoint's `/models` path and reports the result. When the provider returns a model list, the tool also checks whether the configured model appears in that list.
- **导入与导出 / Import and export**：以 JSON 文件导入或导出配置。导入前会预览每条配置的服务商、Base URL、域名和模型，并提示非预期接口；重复或冲突项会跳过，不会静默覆盖现有配置。  
  Import and export configurations as JSON. Before importing, the tool previews each configuration's provider, base URL, domain, and model, warns about unexpected endpoints, and skips duplicates or conflicts instead of silently overwriting existing configurations.
- **清空配置 / Clear all**：可一次清空全部本地配置，清空前需要两次确认。  
  Clear all local configurations after two confirmations.

## 在线体验 | Live Demo

直接在浏览器打开：  
Open it directly in your browser:

**https://haoge-miumiu.github.io/AI-API-Toolbox/**

也可以下载仓库后直接打开 `index.html`，不需要安装依赖或执行构建。  
You can also download the repository and open `index.html` directly. No dependencies or build step are required.

## 使用方法 | How to Use

1. 点击「＋ 新增配置」。  
   Click **＋ 新增配置** (Add configuration).
2. 选择服务商。预设会自动填入接口地址和常用模型，你可以继续修改；自定义接口需要自行填写。  
   Choose a provider. Presets fill in a base URL and a common model name, both of which you can edit. For a custom endpoint, enter these values yourself.
3. 填写配置名称、接口地址、模型名称和你自己的 API Key；Temperature、Max Tokens 和备注可按需填写。  
   Enter a configuration name, base URL, model name, and your own API key. Temperature, max tokens, and notes are optional.
4. 点击「保存配置」。  
   Click **保存配置** (Save configuration).
5. 点击「测试连接」检查接口和 Key。首次测试前请核对弹窗中的目标域名和完整请求地址；只有点击「确认并测试」后，浏览器才会请求所填接口的 `/models` 路径。  
   Click **测试连接** (Test connection) to check the endpoint and key. Before the first test, verify the target domain and full request URL in the dialog. The browser requests the configured endpoint's `/models` path only after you click **确认并测试** (Confirm and test).
6. 有多套配置时，点击「设为当前」切换当前配置。  
   When you have multiple configurations, click **设为当前** (Set as active) to switch the active configuration.
7. 换设备或备份时，使用「导出配置」生成 JSON 文件，再在另一台设备上使用「导入配置」。导入前先在预览中核对服务商、Base URL 和域名，再确认导入。  
   To move to another device or create a backup, export a JSON file and import it on the other device. Before importing, verify the provider, base URL, and domain in the preview, then confirm the import.

接口地址必须是 HTTPS 地址，且不能包含用户名、密码、查询参数或 `#` 片段；仅本机调试时允许 `http://localhost`、`http://127.0.0.1` 或 `http://[::1]`。  
Base URLs must use HTTPS and must not contain a username, password, query string, or `#` fragment. Plain HTTP is allowed only for local development with `http://localhost`, `http://127.0.0.1`, or `http://[::1]`.

如果浏览器无法直连某个接口，可能是网络问题，也可能是服务商不允许网页跨域调用（CORS）。这不一定表示 API Key 无效。  
If the browser cannot connect directly to an endpoint, the cause may be a network problem or the provider's cross-origin (CORS) policy. This does not necessarily mean the API key is invalid.

## API Key 安全说明 | API Key Security

- **导出默认不包含 API Key。**只有在你主动勾选「导出时包含 API Key」，并在随后的确认弹窗中再次确认后，导出文件才会包含真实 Key。含 Key 导出完成后，复选框会自动取消勾选。  
  **Exports do not include API keys by default.** A real key is included only if you actively select “导出时包含 API Key” (Include API keys in export) and confirm again in the following dialog. After an export containing keys completes, the checkbox is cleared automatically.
- 包含真实 Key 的导出文件等同于密码。不要把它发给别人、提交到 Git 仓库，或上传到公开网盘。  
  An export file containing real keys is equivalent to a password. Do not send it to others, commit it to a Git repository, or upload it to public file storage.
- 「复制配置」只复制打码后的 Key，不复制真实 Key。  
  “复制配置” (Copy configuration) copies only a masked key, not the real key.
- 点击「显示 Key」会在屏幕上显示完整 Key，15 秒后自动隐藏；切换配置、关闭相关弹窗或删除配置时也会立即隐藏。只在周围环境安全时使用。  
  Clicking “显示 Key” (Show key) displays the full key on screen and hides it automatically after 15 seconds. It is also hidden immediately when switching configurations, closing related dialogs, or deleting a configuration. Use it only in a safe environment.
- 导入别人提供的配置时，先在预览中核对服务商、Base URL 和域名。重复或冲突项会跳过，不会覆盖现有配置。导入本身不会发送 Key；首次测试连接前还会再次展示目标域名并要求确认，取消时不会发出请求。  
  When importing a configuration from someone else, verify the provider, base URL, and domain in the preview. Duplicates and conflicts are skipped and do not overwrite existing configurations. Importing does not send the key. Before the first connection test, the target domain is shown again for confirmation, and cancelling sends no request.
- 不要把真实 API Key、密码或个人敏感信息写进 Issue、Pull Request、截图或备注。怀疑 Key 已泄露时，立即到服务商后台删除该 Key 并重新生成。  
  Never put real API keys, passwords, or sensitive personal information in issues, pull requests, screenshots, or notes. If you suspect a key has leaked, delete it in the provider's console and generate a new one immediately.

## 数据存储和隐私说明 | Data Storage and Privacy

- 配置保存在当前浏览器的 `localStorage` 中。保存内容包括服务商、配置名称、接口地址、模型、参数、备注、当前配置状态，以及你填写的 API Key。  
  Configurations are stored in the current browser's `localStorage`, including the provider, configuration name, base URL, model, parameters, notes, active-configuration state, and any API key you enter.
- **浏览器本地存储不是加密保险箱。**API Key 以明文形式保存在浏览器本地存储中；能使用已解锁设备或同一浏览器资料的人，可能看到或导出这些数据。不要在公用设备或不受信任的浏览器中保存真实 Key。  
  **Browser local storage is not an encrypted vault.** API keys are stored as plain text in browser local storage. Anyone who can use the unlocked device or the same browser profile may be able to view or export them. Do not store real keys on shared devices or in untrusted browsers.
- 本工具没有自己的后端服务器。保存配置不会把 Key 上传到 GitHub。只有你主动运行连接测试并完成首次域名确认后，浏览器才会把 Key 作为 Bearer Token 直接发送到你在该配置中填写的服务商接口。首次确认记录只保存在当前浏览器，不包含 API Key，也不会进入导出文件。  
  This tool has no backend server of its own. Saving a configuration does not upload the key to GitHub. Only after you start a connection test and complete the first-time domain confirmation does the browser send the key as a Bearer token directly to the provider endpoint entered in that configuration. First-test confirmation records stay in the current browser, do not contain API keys, and are not included in export files.
- 清除浏览器数据、删除浏览器资料或更换浏览器，可能导致本地配置消失。请定期导出备份；备份文件是否包含 Key，取决于导出时是否主动勾选并再次确认。  
  Clearing browser data, deleting the browser profile, or switching browsers may remove local configurations. Export backups regularly. Whether a backup contains keys depends on the export option you select and confirm.

## 贡献指南 | Contributing

欢迎通过 GitHub Issues 报告问题或提出功能建议，也欢迎提交 Pull Request。  
Bug reports, feature requests, and pull requests are welcome through GitHub.

提交反馈或代码前，请注意：

Before submitting feedback or code:

1. 不要包含真实 API Key、密码、个人敏感信息或未打码的截图。  
   Do not include real API keys, passwords, sensitive personal information, or unmasked screenshots.
2. 报告问题时，说明浏览器、操作步骤、预期结果和实际结果；涉及服务商接口时，可以提供打码后的接口地址和模型名。  
   For bug reports, include your browser, steps to reproduce, expected behavior, and actual behavior. For provider-related issues, you may include a masked base URL and the model name.
3. 修改功能时，请同时说明测试方法。测试应使用假 Key 或你自己有权使用的测试配置，不要把真实 Key 写进代码或测试文件。  
   When changing functionality, describe how you tested it. Use fake keys or test configurations you are authorized to use; never put real keys in code or test files.
4. 保持改动范围清晰，并同步更新相关说明，避免 README 描述与实际功能不一致。  
   Keep changes focused and update the relevant documentation so the README stays consistent with the actual behavior.

## MIT License

本项目采用 [MIT License](LICENSE)。  
This project is licensed under the [MIT License](LICENSE).
