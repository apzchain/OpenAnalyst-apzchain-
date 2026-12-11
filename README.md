markdown
<p align="center">
  <a href="https://x.com/OpenAnalystInc"><img src="https://img.shields.io/badge/twitter-follow/OpenAnalystInc?style=flat&logo=x&color=555" alt="X (Twitter)"></a>
  <a href="https://discord.gg/Nr9UTZub"><img src="https://img.shields.io/badge/Discord-OpenAnalyst-5865F2?style=flat&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://www.reddit.com/r/OpenAnalyst/"><img src="https://img.shields.io/badge/Reddit-OpenAnalyst-FF4500?style=flat&logo=reddit&logoColor=white" alt="Reddit OpenAnalyst"></a>
  <a href="https://www.linkedin.com/in/openanalyst-inc/"><img src="https://img.shields.io/badge/LinkedIn-openanalyst--inc-0077B5?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://huggingface.co/OpenAnalyst"><img src="https://img.shields.io/badge/🤗%20Hugging%20Face-OpenAnalyst-yellow" alt="Hugging Face"></a>
  <a href="https://www.kaggle.com/openanalystinc"><img src="https://img.shields.io/badge/Kaggle-openanalystinc-20BEFF?style=flat&logo=kaggle&logoColor=white" alt="Kaggle"></a>
</p>

# 🚀 OpenAnalyst APZChain

> AI agent متن‌باز برای VS Code که مخصوص **تحلیل داده‌های بلاکچین APZChain** و وظایف عمومی برنامه‌نویسی طراحی شده است. این پروژه ادغامی از ویژگی‌های [KiloCode](https://github.com/Kilo-Org/kilocode)، [Roo Code](https://github.com/RooVetGit/Roo-Code) و [Cline](https://github.com/cline/cline) به همراه قابلیت‌های اختصاصی تحلیل زنجیره APZChain است.

- ✨ تولید کد از زبان طبیعی
- ⛓️ **حالت APZChain Analytics** – دستیار تخصصی برای تحلیل on-chain، قراردادهای هوشمند و تراکنش‌های APZChain
- 📊 **حالت Data Analytics** – تحلیل داده، آمار و یادگیری ماشین
- ✅ بررسی خودکار خروجی‌ها توسط agent
- 🧪 اجرای دستورات ترمینال
- 🌐 خودکارسازی مرورگر
- 🤖 پشتیبانی از جدیدترین مدل‌های AI
- 🎁 پشتیبانی از API Key شخصی

- [صفحه اصلی رسمی OpenAnalyst](https://openanalyst.com)

---

## ویژگی‌های کلیدی

- **تولید کد با زبان طبیعی** – کد را با توصیف کلامی بسازید.
- **حالت APZChain Analytics** – تحلیل تراکنش‌ها، کیف‌پول‌ها، قراردادهای هوشمند و رویدادهای شبکه APZChain.
- **حالت Data Analytics** – پشتیبانی از `pandas`، `numpy`، `matplotlib`، `scikit-learn` و تحلیل آماری.
- **تولید نمودار و بصری‌سازی داده** – راهنمایی هوشمند برای نمایش داده‌های on-chain.
- **اتوماسیون وظایف تکراری** – خودکارسازی کارهای روزمره کدنویسی.
- **ریفکتور خودکار** – بازسازی و بهبود کدهای موجود.
- **MCP Server Marketplace** – یافتن و استفاده آسان از سرورهای MCP برای توسعه قابلیت‌های agent.
- **حالت‌های چندگانه** – سوئیچ بی‌درنگ بین نقش‌های **Data Analyst**، **Code**، **Ask** و **Debug** و امکان ساخت حالت سفارشی.

---

## 📡 APZChain Integration

OpenAnalyst APZChain امکانات زیر را برای کار با شبکه APZChain فراهم می‌کند:

| قابلیت | توضیح |
|--------|-------|
| 🔍 **Explorer Query** | جستجوی مستقیم تراکنش‌ها، بلاک‌ها و آدرس‌ها در APZChain |
| 📜 **Smart Contract Analyzer** | بررسی و توضیح کد قراردادهای هوشمند مستقرشده روی APZChain |
| 📈 **On-chain Metrics** | محاسبه شاخص‌های on-chain مانند TVL، حجم تراکنش، و فعالیت کیف‌پول‌ها |
| 🧾 **Transaction Tracing** | ردیابی مسیر تراکنش‌ها و شناسایی الگوهای مشکوک |
| 🪙 **Token Analytics** | تحلیل توکن‌های بومی و قراردادهای ERC-20/ERC-721 روی APZChain |

### پیش‌نیازها

- Node.js نسخه ۲۰ یا بالاتر
- VS Code نسخه ۱.۸۴ یا بالاتر
- دسترسی به RPC endpoint شبکه APZChain (Mainnet / Testnet)

### راه‌اندازی سریع

```bash
# کلون کردن مخزن
git clone https://github.com/OpenAnalystInc/openanalyst-apzchain.git
cd openanalyst-apzchain

# نصب وابستگی‌ها
npm install

# بیلد افزونه
npm run build

# اجرا در حالت توسعه (F5 در VS Code)
```

تنظیمات APZChain

در تنظیمات افزونه، مقادیر زیر را وارد کنید:

```json
{
  "openanalyst.apzchain.rpcUrl": "https://rpc.apzchain.io",
  "openanalyst.apzchain.explorerUrl": "https://explorer.apzchain.io",
  "openanalyst.apzchain.chainId": 12345,
  "openanalyst.apzchain.apiKey": "<YOUR_API_KEY>"
}
```

⚠️ توجه: برای استفاده از مدل‌های هوش مصنوعی (Claude 4 Sonnet/Opus، Gemini 2.5 Pro و …) در حال حاضر باید کلید API خودتان را وارد کنید، چون سیستم احراز هویت داخلی همچنان در حال توسعه است.

---

🧬 تبار پروژه

OpenAnalyst APZChain بر پایه زنجیره‌ی زیر شکل گرفته است:

```
Cline  →  Roo Code  →  KiloCode  →  OpenAnalyst  →  OpenAnalyst APZChain
```

این تبار باعث شده تمام قابلیت‌های سه پروژه اولیه به همراه بهبودهای اختصاصی OpenAnalyst و یکپارچه‌سازی با APZChain در یک افزونه واحد جمع شوند.

---

🧩 حالت‌های عملیاتی

حالت کاربرد
APZChain Analyst تحلیل داده‌های on-chain شبکه APZChain
Data Analyst تحلیل داده با پایتون، Jupyter، آمار و ML
Code نوشتن، تغییر و ریفکتور کد
Ask پاسخ به سؤالات و توضیح مفاهیم
Debug تشخیص و رفع باگ

همچنین می‌توانید حالت‌های سفارشی خودتان را با استفاده از custom modes تعریف کنید.

---

🛠️ توسعه افزونه

برای جزئیات بیلد و توسعه، فایل DEVELOPMENT.md را ببینید.

اسکریپت‌های پرکاربرد

```bash
npm run build        # بیلد production
npm run watch        # بیلد در حالت watch
npm run test         # اجرای تست‌ها
npm run lint         # اجرای linter
npm run package      # ساخت فایل .vsix
```

---

🤝 مشارکت

از مشارکت شما استقبال می‌کنیم! لطفاً قبل از ارسال Pull Request:

1. یک Issue برای شرح تغییر ایجاد کنید.
2. از شاخه‌ی main یک branch جدید بسازید.
3. تست‌ها و linter را اجرا کنید.
4. PR خود را با توضیحات کامل ارسال کنید.

---

📄 لایسنس

این پروژه تحت لایسنس Apache 2.0 منتشر می‌شود. برای جزئیات فایل LICENSE را ببینید.

---

🔗 لینک‌های مفید

· 🌐 وب‌سایت OpenAnalyst
· 📚 مستندات APZChain
· 💬 Discord Community
· 🐦 X (Twitter)
· 🤗 Hugging Face

---

<p align="center"><em>ساخته شده با ❤️ توسط تیم OpenAnalyst</em></p>
```