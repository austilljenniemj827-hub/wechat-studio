# WeChat Studio

轻量、开源、本地优先的公众号图片工作台。面向公众号编辑、视觉设计师及内容运营人员，将长图切割、压缩、尺寸调整整合在一个无需安装的网页中。

**版本：v0.1.0** · MIT License · 非微信官方产品。

## 快速开始

下载本仓库，解压后使用现代浏览器直接打开 `index.html`。不需要安装 Node.js、配置服务器或注册账号。

1. 点击或拖入一张 PNG、JPEG 或 WebP 图片。
2. 选择长图切割、图片压缩或尺寸调整，设置参数。
3. 点击「生成图片」，预览结果，逐张下载或下载全部 ZIP。

## 功能

- 长图切割：按固定像素高度或指定张数等分，按从上到下的顺序编号，不重叠、不漏行。
- 图片压缩：JPEG/WebP 质量可调，显示实际体积变化；PNG 保留无损格式。
- 尺寸调整：支持锁定比例或自定义宽高；取消锁定可能拉伸图片。
- 本地处理：使用浏览器 Canvas 与 Blob API，无外部依赖、无上传、无分析脚本。
- 批量导出：单独保存结果，或生成包含全部结果的 ZIP 文件（ZIP 使用 store 模式，不额外压缩）。

## 当前限制

- 一次处理一张图片；尚无手动拖动切割线、批量输入、公众号直接发布功能。
- 支持 PNG/JPEG/WebP 静态图片，不支持 PSD、SVG、GIF 动画等；Canvas 导出不会保留原始 EXIF/ICC 等元数据。JPEG 会用白色填充透明区域。
- 输入限制：100 MB、单边 16,384 px、总像素 40,000,000；输出单张同样受尺寸限制，最多 200 张切片。实际能力取决于设备内存与浏览器 Canvas 支持。
- 压缩不保证一定变小；WebP 编码依赖浏览器支持。输出尺寸和格式不代表一定满足微信平台最新上传限制，请以实际发布页面为准。
- 尚未完成跨浏览器、移动端全面测试；使用前请保留原始设计稿。

## 部署到 GitHub Pages

1. 创建公开仓库 `wechat-studio`，将本目录下的文件上传到仓库根目录。
2. 打开 Settings → Pages，Source 选择 Deploy from a branch，选择 `main` 和 `/ (root)`，保存。
3. GitHub Pages 部署成功后，使用页面显示的 URL 访问。也可以直接下载 HTML 离线使用。

## 贡献

欢迎通过 Issues 提交可复现的问题、功能建议或 Pull Requests。请勿在 Issue 中上传涉及个人隐私、企业保密或版权受限的原图。修改前可阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## English

WeChat Studio is a lightweight, local-first browser utility for preparing images for WeChat articles and other image-based publishing workflows. It splits tall images by height or count, compresses JPEG/WebP, resizes images, previews results and exports a ZIP. Open `index.html` in a modern browser. No server, dependencies, account or uploads are required. This is an independent project, not affiliated with WeChat or Tencent. Current limitations are documented above; this is an initial release, not a production guarantee.

## License

[MIT](LICENSE). See the license for permissions and warranty disclaimer.
