<p align="center">
  <img src="assets/banner.png" alt="Alura Scanner — Consent-first security analysis for FiveM & VMP roleplay communities" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-preview-F4B740?style=for-the-badge&labelColor=0B0B0E" alt="Status: preview" />
  <img src="https://img.shields.io/badge/platform-Windows-E53945?style=for-the-badge&labelColor=0B0B0E&logo=windows&logoColor=white" alt="Platform: Windows" />
  <img src="https://img.shields.io/badge/built%20with-.NET-E53945?style=for-the-badge&labelColor=0B0B0E&logo=dotnet&logoColor=white" alt="Built with .NET" />
  <img src="https://img.shields.io/badge/for-FiveM%20%C2%B7%20VMP-E53945?style=for-the-badge&labelColor=0B0B0E" alt="For FiveM and VMP" />
</p>

<p align="center">
  <a href="#-overview">Overview</a> ·
  <a href="#-product-components">Components</a> ·
  <a href="#-how-a-scan-session-works">How it works</a> ·
  <a href="#-privacy-and-safety-principles">Privacy</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="#-معرفی-فارسی">فارسی</a>
</p>

---

## 🔎 Overview

**Alura Scanner** is a security investigation platform being developed by [AluraDev](https://aluradev.ir) for **FiveM** and **VMP** roleplay communities. It gives server teams a structured way to review technical indicators and submitted reports — **without turning scanner output into an automatic ban decision.**

Most anti-cheat tools work silently and decide for you. Alura Scanner takes the opposite approach:

- **The player is asked first.** Nothing is analyzed until the player has seen the scope and agreed.
- **Findings are evidence, not verdicts.** Results explain *why* something was flagged so a person can judge it.
- **People make the final call.** Authorized staff review reports and decide what happens next.

This repository is the **public product showcase**. It contains product information only — no application source code, private infrastructure configuration, signing keys, release binaries, or internal development history.

> [!NOTE]
> **Development status: active development / preview.** The current implementation includes a central API foundation, organization and licensing workflows, Manager and Checker desktop clients, encrypted report handling, and an initial consent-based local Lua analysis workflow. It is **not yet** a complete full-system or live anti-cheat scanner and is not presented as production-ready.

## 🧩 Product components

<p align="center">
  <img src="assets/components.png" alt="Product components: Master Admin, Scanner Manager, Scanner Checker and Alura Central API" width="100%" />
</p>

| Component | Who uses it | Purpose |
| --- | --- | --- |
| **Alura Master Admin** | Alura team | Internal administration for organizations, licenses, and administrative operations. |
| **Alura Scanner Manager** | Server owners & admins | Manage members and devices, create scan sessions, and review reports. |
| **Alura Scanner Checker** | Players | Review the requested scope, explicitly consent, and select Lua files for local analysis. |
| **Alura Central API** | All official clients | Authentication, licensing, session lifecycle, organization boundaries, and report workflows. |

## 🔄 How a scan session works

<p align="center">
  <img src="assets/flow.png" alt="Scan session flow: create session, review scope, consent, local analysis, optional submission, human review" width="100%" />
</p>

1. An organization administrator creates a **time-limited, one-time** scan session.
2. The player opens Checker and reviews the organization and requested scope.
3. The player **explicitly chooses** whether to proceed.
4. In the current preview, the player selects Lua files for **local** static analysis.
5. The player **separately decides** whether to submit the resulting report.
6. Authorized organization members review submitted reports.

The Checker **does not execute** selected Lua files and **does not upload** the source files as part of the current analysis workflow.

## ✅ Current capabilities

<table>
<tr>
<td width="50%" valign="top">

**🔐 Access & organizations**
- Organization-aware authentication
- Role-based access for owners, admins and reviewers
- Audit-oriented administration and session history

**🪪 Licensing & devices**
- License verification using signed license artifacts
- One active Manager device per organization

</td>
<td width="50%" valign="top">

**🎫 Sessions & consent**
- One-time Checker session codes with expiry
- Server-side session lifecycle tracking
- Explicit consent before local file analysis

**🧪 Analysis & reports**
- Local static analysis of player-selected Lua files
- Evidence-oriented findings for human review
- Encrypted report storage, organization-scoped access

</td>
</tr>
</table>

## 📐 Current analysis scope

The current Checker preview is deliberately limited to **Lua files that the player manually selects**. File count, file size, and input validation limits apply.

| Capability | Status |
| --- | --- |
| Local static analysis of player-selected Lua files | ✅ Available in preview |
| Whole-system inspection | ⏳ Not yet available |
| Process or memory inspection | ⏳ Not yet available |
| Live telemetry | ⏳ Not yet available |
| Automatic game-directory discovery | ⏳ Not yet available |
| Compiled / encrypted payload analysis | ⏳ Not yet available |
| Deep forensics | ⏳ Not yet available |

> [!IMPORTANT]
> A session label such as “Full” or “Live” should **not** be read as proof that those broader scan capabilities are already implemented.

## 🛡️ Privacy and safety principles

| Principle | What it means |
| --- | --- |
| **Consent first** | Consent is required before the local scan workflow begins. |
| **Separate submission** | Submitting a report is a separate choice from running the analysis. |
| **Files stay local** | Source Lua files are not uploaded by the current Checker workflow. |
| **Indicators, not proof** | Findings are leads for investigation, not proof of misconduct. |
| **No automatic bans** | Scanner output never bans a player by itself. |
| **No invasive techniques** | No kernel driver, stealth operation, process injection, credential harvesting, or private-message collection is part of the product scope. |

## 👥 Who it's for

- **Server owners** who want a fair, documented process for investigating cheating reports.
- **Staff and admin teams** who need clear evidence instead of a black-box score.
- **Players** who want to know exactly what is checked — and to say yes or no.

## 🗺️ Roadmap

Before a production release, the project still requires:

- [ ] Broader scan-module implementation
- [ ] Staging validation
- [ ] Visual and accessibility review
- [ ] Signed Windows releases
- [ ] Secure update verification
- [ ] Operational key management
- [ ] External security review

## 🖼️ Screenshots

Authentic screenshots of the desktop applications will be added here after the project team publishes approved captures. No mockups or unrelated images are presented as real product screenshots — the images on this page are explanatory graphics, not product screenshots.

## ❓ FAQ

<details>
<summary><b>Does Alura Scanner ban players automatically?</b></summary>
<br/>
No. Scanner output is evidence for a human reviewer. Decisions are made by the server's authorized staff.
</details>

<details>
<summary><b>Are my files uploaded?</b></summary>
<br/>
Not in the current workflow. Selected Lua files are analyzed locally on the player's PC, and only the resulting report is sent — and only if the player separately agrees to submit it.
</details>

<details>
<summary><b>Can a scan run without my knowledge?</b></summary>
<br/>
No. The player must open the Checker, review the scope, and explicitly consent before any analysis starts.
</details>

<details>
<summary><b>Can I download it now?</b></summary>
<br/>
Not yet. Alura Scanner is in active development and this page is not a download page. Follow our channels below for release news.
</details>

<details>
<summary><b>Where is the source code?</b></summary>
<br/>
Development happens in a private repository. This public repository is a product showcase only.
</details>

---

<div dir="rtl" align="right">

## 🇮🇷 معرفی فارسی

**Alura Scanner** یک پلتفرم بررسی امنیتی است که تیم [AluraDev](https://aluradev.ir) برای جامعه‌ی سرورهای رول‌پلی **FiveM** و **VMP** در حال توسعه‌ی آن است. هدف آن این است که تیم مدیریت سرور بتواند شواهد فنی و گزارش‌ها را به‌شکل منظم بررسی کند — **بدون اینکه خروجی اسکنر خودکار به بن شدن بازیکن منجر شود.**

بیشتر ابزارهای ضدتقلب بی‌صدا کار می‌کنند و خودشان تصمیم می‌گیرند. Alura Scanner برعکس عمل می‌کند:

- **اول از بازیکن اجازه گرفته می‌شود.** تا بازیکن محدوده‌ی بررسی را نبیند و تأیید نکند، هیچ تحلیلی انجام نمی‌شود.
- **نتایج، شاهد هستند نه حکم.** خروجی توضیح می‌دهد *چرا* چیزی مشکوک است تا یک انسان درباره‌اش قضاوت کند.
- **تصمیم نهایی با انسان است.** کادر مجاز سرور گزارش‌ها را بررسی و تصمیم‌گیری می‌کند.

این ریپازیتوری **صفحه‌ی معرفی عمومی محصول** است و فقط اطلاعات محصول را دارد؛ کد منبع، تنظیمات زیرساخت، کلیدهای امضا و فایل‌های اجرایی در آن قرار ندارد.

> [!NOTE]
> **وضعیت: در حال توسعه / نسخه‌ی پیش‌نمایش.** در حال حاضر API مرکزی، مدیریت سازمان‌ها و لایسنس‌ها، برنامه‌های Manager و Checker، ذخیره‌ی رمزنگاری‌شده‌ی گزارش‌ها و اولین نسخه‌ی تحلیل محلی فایل‌های Lua با رضایت بازیکن پیاده‌سازی شده است. این محصول **هنوز** یک اسکنر کامل سیستم یا ضدتقلب زنده نیست و آماده‌ی استفاده‌ی عمومی معرفی نمی‌شود.

### 🧩 اجزای محصول

| بخش | کاربر | کاربرد |
| --- | --- | --- |
| **Alura Master Admin** | تیم Alura | مدیریت داخلی سازمان‌ها، لایسنس‌ها و عملیات مدیریتی |
| **Alura Scanner Manager** | مالکان و ادمین‌های سرور | مدیریت اعضا و دستگاه‌ها، ساخت جلسه‌ی اسکن و بررسی گزارش‌ها |
| **Alura Scanner Checker** | بازیکنان | دیدن محدوده‌ی بررسی، اعلام رضایت و انتخاب فایل‌های Lua برای تحلیل محلی |
| **Alura Central API** | همه‌ی برنامه‌های رسمی | احراز هویت، لایسنس، چرخه‌ی جلسات، جداسازی سازمان‌ها و گزارش‌ها |

### 🔄 یک جلسه‌ی اسکن چطور انجام می‌شود

1. ادمین سرور یک جلسه‌ی اسکن **یک‌بار مصرف و زمان‌دار** می‌سازد.
2. بازیکن برنامه‌ی Checker را باز می‌کند و سازمان و محدوده‌ی بررسی را می‌بیند.
3. بازیکن **خودش انتخاب می‌کند** که ادامه بدهد یا نه.
4. در نسخه‌ی فعلی، بازیکن فایل‌های Lua را انتخاب می‌کند تا **روی سیستم خودش** تحلیل شوند.
5. بازیکن **جداگانه تصمیم می‌گیرد** که گزارش را ارسال کند یا نه.
6. اعضای مجاز سرور گزارش ارسال‌شده را بررسی می‌کنند.

برنامه‌ی Checker فایل‌های انتخاب‌شده را **اجرا نمی‌کند** و در روند فعلی، خود فایل‌ها را **آپلود نمی‌کند**.

### ✅ امکانات فعلی

- ورود و دسترسی بر اساس سازمان و نقش کاربر
- بررسی لایسنس با فایل‌های امضاشده
- فقط یک دستگاه Manager فعال برای هر سازمان
- کدهای یک‌بار مصرف و زمان‌دار برای جلسات Checker
- گرفتن رضایت صریح قبل از تحلیل فایل‌ها
- تحلیل ایستا و محلی فایل‌های Lua انتخاب‌شده توسط بازیکن
- نتایج مبتنی بر شواهد برای بررسی انسانی
- ذخیره‌ی رمزنگاری‌شده‌ی گزارش‌ها با دسترسی محدود به همان سازمان
- ثبت رویدادها و تاریخچه‌ی جلسات

### 📐 محدوده‌ی فعلی تحلیل

نسخه‌ی فعلی Checker عمداً فقط **فایل‌های Lua که بازیکن خودش انتخاب می‌کند** را بررسی می‌کند و محدودیت تعداد و حجم فایل دارد.

**هنوز در دسترس نیست:** بررسی کل سیستم، بررسی پروسس و حافظه، مانیتورینگ زنده، پیدا کردن خودکار پوشه‌ی بازی، تحلیل فایل‌های کامپایل‌شده یا رمزنگاری‌شده، و بررسی‌های عمیق فارنزیک.

برچسب‌هایی مثل «Full» یا «Live» روی جلسه، به این معنی نیست که این قابلیت‌ها پیاده‌سازی شده‌اند.

### 🛡️ اصول حریم خصوصی و امنیت

- قبل از شروع اسکن، رضایت بازیکن الزامی است.
- ارسال گزارش، تصمیمی جدا از اجرای تحلیل است.
- فایل‌های Lua در روند فعلی آپلود نمی‌شوند.
- نتایج، سرنخ برای بررسی هستند، نه اثبات تخلف.
- خروجی اسکنر هیچ‌وقت به‌تنهایی بازیکن را بن نمی‌کند.
- درایور کرنل، اجرای مخفیانه، تزریق به پروسس، جمع‌آوری رمز عبور یا خواندن پیام‌های خصوصی **جزو این محصول نیست**.

### 🗺️ نقشه‌ی راه

قبل از انتشار نسخه‌ی نهایی، این کارها باقی مانده است: تکمیل ماژول‌های اسکن، تست در محیط staging، بازبینی ظاهر و دسترس‌پذیری، انتشار نسخه‌های امضاشده‌ی ویندوز، بررسی امن آپدیت‌ها، مدیریت کلیدها و بازبینی امنیتی توسط تیم مستقل.

### ❓ سؤالات رایج

- **آیا بازیکن خودکار بن می‌شود؟** خیر. تصمیم با کادر مجاز سرور است.
- **فایل‌های من آپلود می‌شود؟** در روند فعلی خیر. فقط گزارش، و آن هم با تأیید جداگانه‌ی شما، ارسال می‌شود.
- **ممکن است بدون اطلاع من اسکن انجام شود؟** خیر. بدون باز کردن Checker و تأیید شما هیچ تحلیلی شروع نمی‌شود.
- **الان می‌توانم دانلودش کنم؟** هنوز خیر. برای خبر انتشار، کانال‌های ما را دنبال کنید.

</div>

---

## 📬 Contact

<p align="center">
  <a href="https://aluradev.ir"><img src="https://img.shields.io/badge/Website-aluradev.ir-E53945?style=for-the-badge&labelColor=0B0B0E&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://t.me/AluraDev"><img src="https://img.shields.io/badge/Telegram-@AluraDev-E53945?style=for-the-badge&labelColor=0B0B0E&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="https://discord.gg/dYcDpt42sx"><img src="https://img.shields.io/badge/Discord-Join-E53945?style=for-the-badge&labelColor=0B0B0E&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://instagram.com/aluradev.ir"><img src="https://img.shields.io/badge/Instagram-@aluradev.ir-E53945?style=for-the-badge&labelColor=0B0B0E&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

- **Developer:** [AluraDev](https://aluradev.ir) · [GitHub](https://github.com/aluradev-ir)
- **Security issues:** please report privately — see the [Security Policy](https://github.com/aluradev-ir/.github/blob/main/SECURITY.md).
- **Private development repository:** not linked publicly.

---

<p align="center">
  <sub>© AluraDev. Alura Scanner is an actively developed product. Images on this page are explanatory graphics, not product screenshots.</sub>
</p>
