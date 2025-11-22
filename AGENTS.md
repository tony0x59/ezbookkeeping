# Repository Guidelines

## 项目结构与模块组织
项目由 Go 服务和 Vue 3 + Vite 客户端组成：命令入口在 `cmd/`，业务与工具代码集中在 `pkg/`，默认配置位于 `conf/ezbookkeeping.ini`。前端全部放在 `src/`，`desktop-main.ts` 与 `mobile-main.ts` 启动桌面/移动壳，视图组件在 `components/`、`views/`，状态使用 `stores/` 内的 Pinia。样式归档于 `styles/` 及 `mobile-*.scss`，静态资源来自 `public/`，安装模板在 `templates/`，而 `testdata/` 保存可重复的后端样例。

## 构建、测试与开发命令
初次克隆后运行 `npm install`。`npm run serve` 启动带热更新的 Vite 开发服，`npm run build` 生成 `dist/`，`npm run serve:dist` 用于本地预览，`npm run lint` 先执行 `vue-tsc` 再自动修复 ESLint。Go 端使用 `go test ./...` 回归，`./build.sh package -o ezbookkeeping.tar.gz`（或 `.bat`/`.ps1`）产出归档，`./build.sh docker` 复现 CI 镜像构建。

## 编码风格与命名规范
TypeScript 统一四空格缩进，组件用 PascalCase，目录与文件多用 kebab-case；Pinia store 导出为 `useXxxStore`，通用常量放在 `src/consts`。SCSS 尽量保持局部作用域，避免污染全局。提交前必须通过 `npm run lint` 和 `vue-tsc`。Go 代码需 `gofmt`，包名保持单数（如 `pkg/utils`），所有对 I/O 或超时敏感的公开 API 应接受 `context.Context`。

## 测试指南
前端测试放在 `src/**/__tests__` 并命名为 `*.spec.ts`，依照 `jest.config.ts` 运行，必要时 mock Axios。后端测试与包路径一致（例如 `pkg/services/accounts_test.go`），共享 `testdata/` 数据。变更文件建议覆盖率不低于 80%，优先扩展表驱动用例。提交 PR 前依序执行 `npm run lint`、`npm run test`、`go test ./...` 并确认通过。

## 提交与 Pull Request 指南
提交信息保持简短的祈使句，可参考历史如 `show confirm dialog before opening external link`；关联议题用 `(#123)` 形式，并避免提交构建产物。PR 描述需包含变更摘要、关联 issue、关键命令输出，以及涉及前端界面时的截图或 GIF；新增配置或迁移要在说明中清楚列出，方便部署者跟进。

## 安全与配置提示
切勿把真实密钥写入仓库，环境差异通过外部配置并在 `conf/ezbookkeeping.ini` 记录默认值。调试 OAuth 或 Webhook 时优先使用 `pkg/auth/oauth2/provider/` 下的模拟实现。修改 Docker 或服务入口时确保默认只开放 `8080` 端口，新增的环境变量也要同步更新 `templates/`，以免下游打包缺失配置。
