# 第三方组件声明（Third-Party Notices）

本仓库自行编写的业务代码采用 MIT 许可证（见 `LICENSE`）。以下第三方组件被打包/内联在 `商务跟单.html` 中，其原始许可证条款继续适用，**不被 MIT 许可证覆盖**。

## pdf.js（pdfjs-dist）

- **版本**：3.11（内联离线主库与 Worker）
- **版权**：Copyright 2023 Mozilla Foundation
- **许可证**：Apache License, Version 2.0
- **用途**：本地解析 PDF 并提取文字（用于录入时识别上游单据）
- **许可证全文**：http://www.apache.org/licenses/LICENSE-2.0
- **源码仓库**：https://github.com/mozilla/pdf.js

### Apache-2.0 要点摘要（以官方原文为准）

- 本组件按 "AS IS" 提供，不提供任何明示或默示担保。
- 再分发时需保留版权声明、许可证文本与免责声明。
- 如需完整许可证条款，请参阅上述 Apache-2.0 官方链接。

## 其它依赖

- 表格（XLSX）导出：仓库内自行实现的 ZIP / XLSX 打包逻辑，未引入第三方 npm 包。
- 无其它运行时第三方库、CDN 资源或外部服务依赖。
