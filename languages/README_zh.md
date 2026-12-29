# E-Rechnung Studio

**在浏览器里生成 XRechnung 与发票 PDF。**

[English](../README.md) | 中文 | [Deutsch](README_de.md) | [Español](README_es.md) | [日本語](README_ja.md) | [Français](README_fr.md)

E-Rechnung Studio 是一个 Chrome / Edge 扩展（Manifest V3），直接在浏览器中开具发票：结构化的 **XRechnung 3.0（UBL 2.1、EN 16931）** XML 和清晰可读的 **A4 PDF**。公司信息、客户、发票以及生成的文件都保存在本地设备上，无需账户、不上传、无遥测。

## 功能

- **公司信息与银行账户**：开票方、联系人、税号/增值税号、IBAN/BIC、付款条件与发票编号格式。
- **客户管理**：新建、编辑、搜索客户；开具时把客户信息快照写入发票。每个客户可查看发票历史和未结金额。
- **服务模板**：把常用明细行保存一次，在编辑器中一键插入。
- **发票编辑器**，带 A4 实时预览、真实 PDF 预览和实时合计：
  - 明细行支持描述、数量（支持小数）、单位、单价以及 19%、7% 或 0% 增值税。
  - 服务日期或服务期间、到期日、订单参考号、买方参考号/Leitweg-ID。
  - **小规模企业规则（§ 19 UStG）**：0% 增值税、税类别 E、自动附注，并可填写上年营业额用于核对法定限额。
  - **反向征税（欧盟 B2B / § 13b UStG）**：0% 增值税、税类别 AE 与 `VATEX-EU-AE`，校验双方增值税号。
  - **红冲发票（Storno）**：发票类型 381，负数量与负金额，引用原始发票并附加专门说明。原发票保持不变并标记为已红冲。红冲不占免费额度。
- **开具并下载**：分配发票编号（跳过已用编号，手动输入编号后同步推进计数器），生成 `<编号>_Rechnung_<客户>.xml` 和 `.pdf`，并不可修改地保存在本地。
- **PDF 中的 GiroCode**：SEPA 付款二维码（EPC069-12），包含金额与用途说明，可用银行 App 扫码。
- **催款单**：针对未付发票生成单页 PDF，列明发票引用、未结金额、新的 7 天付款期限、银行信息和 GiroCode。
- **开具前校验**：必填项（§ 14 UStG / XRechnung）、日期逻辑、重复编号、IBAN 校验位、德国增值税号格式与校验位（ISO 7064 MOD 11,10）、合计与舍入。
- **发票列表**：搜索、筛选（未付 / 逾期 / 已付 / 已开具 / 草稿）、已付状态、逾期标红、年度概览（净额、总额、未结与逾期金额；§ 19 限额进度，填写上年营业额后一并显示）。草稿可编辑和删除；已开具发票不可修改，可作为新草稿复制或红冲。
- **年度归档与导出**：每年一个 ZIP（XML、PDF 和 CSV 概览）；供会计使用的全部发票 CSV 导出（21 列，UTF-8 带 BOM）；包含 XML 和 PDF 的完整 JSON 备份/恢复，30 天未备份会提醒。
- **六种界面语言**：德语、英语、西班牙语、法语、日语和中文。发票文档本身（PDF 和 XML）保持德语，以符合法定文本。

## 隐私与权限

| 权限 | 用途 |
|---|---|
| `storage` | 在本地保存公司信息、客户、编号计数器、设置和授权状态 |
| `unlimitedStorage` | 存放更大的本地发票记录和公司 Logo |
| `downloads` | 下载 XML、PDF、催款单、CSV、ZIP 归档和 JSON 备份 |
| `https://api.annmax1983.com/*` | 仅用于授权激活与校验 |

- 不含内容脚本，不访问你浏览的网页，没有 `tabs` 或 `scripting` 权限。
- 无统计、无遥测、无账户。免费功能不发起任何网络请求。
- 无远程代码：所有脚本和 `pdf-lib` 都随扩展包提供（CSP `script-src 'self'`）。

## 免费与 Pro

- **免费版**：每个自然月最多开具 3 张发票（Europe/Berlin）。核心功能全部包含：编辑器、XRechnung XML 与 PDF、GiroCode、红冲、催款单、CSV 导出、年度归档和备份。草稿不限量，红冲发票不占额度。
- **Pro**：发票数量不限，并可在发票和 PDF 上显示公司 Logo。一次性授权，不是订阅。

授权最多每两小时校验一次。没有授权码时不发起任何网络请求；授权服务器无法连接时，未过期的缓存授权继续可用。

## 构建

```bash
npm install
npm test                  # node --test tests/*.test.mjs — 75 项测试
npm run locales           # 从 scripts/locales-data.mjs 重新生成 _locales/<lang>/messages.json
npm run locales:check     # 校验六种语言（key、占位符、长度限制）
npm run icons             # 生成 icons/icon{16,32,48,128,220}.png
npm run build             # 压缩、校验并输出 publish/erechnung-studio-v<version>.zip
```

版本不一致、manifest 或打包页面引用的文件缺失、某个语言缺 key、HTML/JS 用到的 `data-i18n` key 没有文案时，`npm run build` 会直接失败。

## 商店截图

```bash
node tools/shoot.js
```

生成 5 张 1280×800 截图（Chrome 应用商店与 Edge 加载项要求尺寸）、1400×560 的 `promo.png` 和 440×280 的 `erechnung-promo.png`。每张都是真实工作区页面，`chrome.*` 由 `tools/harness/mock-chrome.js` 应答；Chrome 137+ 已禁用命令行 `--load-extension`，因此不会真的安装扩展。`promo.html` 就是那张 1400×560 宣传图。

## 页面

`index.html`（落地页）与 `privacy-policy.html` 随商店提交使用。两者各自带六语言数据模型和小型渲染器。文案在 `tools/make-pages.js` 中；运行 `node tools/make-pages.js` 从 `tools/templates/` 重新生成两页——请改数据，不要改生成的标记。`promo.html` 是 1400×560 宣传图。

## 目录结构

```
manifest.json         MV3 manifest（权限、图标、popup、service worker）
background.js         service worker：打开工作区标签页
license.js            授权客户端（激活 / 校验 / 缓存回退）
lib/format.js         德语格式化与解析，金额以整分为单位
lib/iban.js           IBAN 校验、格式化与归一化
lib/calc.js           明细与税额计算、舍入、§ 19、反向征税、红冲
lib/numbering.js      编号格式与按年计数器
lib/validate.js       必填项、日期、税务规则、IBAN 与增值税号校验
lib/vatid.js          德国增值税号格式与 ISO 7064 MOD 11,10 校验位
lib/xml-ubl.js        XRechnung 3.0 UBL 2.1 序列化
lib/pdf.js            基于 pdf-lib 的 PDF 渲染、GiroCode 与催款单
lib/insights.js       逾期、客户汇总、备份提醒、§ 19 限额
lib/storage.js        chrome.storage.local + IndexedDB 存发票与文件
lib/backup.js         完整 JSON 备份与恢复
lib/csv.js            全部发票 CSV 导出
lib/quota.js          免费版每月额度（Europe/Berlin）
lib/girocode.js       EPC069-12 GiroCode 载荷
lib/zip-store.js      年度归档 ZIP 写入器
lib/i18n.js           通过 chrome.i18n 实现六语界面，回退德语
lib/vendor/           打包的 pdf-lib 与 qrcode-generator
app/                  工作区：列表、编辑器、客户、设置、授权、帮助
popup/                工具栏弹窗：入口、配额、最近发票、授权
_locales/             六种界面语言（由 scripts/locales-data.mjs 生成）
icons/                扩展图标
scripts/              构建、图标、语言数据与生成器
tests/                node --test 测试集
store-listing/        六种商店文案
screenshots/          商店截图与宣传图
tools/                截图工具、页面模板与生成器
languages/            README_de / es / fr / ja / zh
```

## 已知限制

- 无论界面语言是什么，发票文档（PDF 与 XML）均保持德语。
- 当前版本生成 XRechnung XML 加独立 PDF，不包含 ZUGFeRD（内嵌 CII XML 的 PDF/A-3）。
- 未内置 KoSIT 校验器，也尚未实现 XRechnung 4.0；如需正式校验，请用会计软件或官方校验器检查 XML。
- 扩展不通过邮件发送发票，也不存入云端；文件直接写入下载文件夹。
- 适用于桌面版 Chrome 与 Microsoft Edge（Manifest V3，Chrome 116+），与 Google、Microsoft 无关。
- E-Rechnung Studio 帮助创建和检查发票，不构成税务或法律意见。发票的法定保存与归档仍由你负责。

更多工具与支持：https://annmax1983.com/extensions/erechnung
