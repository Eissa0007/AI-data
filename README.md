# Eissa AI Chat 🇪🇬 (عيسي علي AI)

واجهة دردشة ذكية (Chat Interface) مبنية باستخدام HTML و JavaScript، ومتصلة بـ `n8n` (Backend) وقاعدة بيانات `PostgreSQL` (Prisma)، وتستخدم نماذج الذكاء الاصطناعي (مثل Groq أو DeepSeek) للرد باللهجة المصرية العامية.

## 🚀 المميزات (Features)

- 💬 **واجهة دردشة سريعة ومتجاوبة**: تعمل بشكل ممتاز على الموبايل والكمبيوتر.
- 🇪🇬 **لهجة مصرية أصيلة**: مساعد ذكي يتحدث بالعامية المصرية ودمه خفيف.
- 🧠 **ذاكرة المحادثة (Memory)**: يتذكر سياق المحادثة بفضل `Simple Memory` في n8n.
- 💾 **حفظ المحادثات**: يتم حفظ الرسائل والردود في قاعدة بيانات PostgreSQL.
- ⚡ **نشر سريع**: مستضاف على Cloudflare Pages/Workers.

## 🛠️ التكنولوجيا المستخدمة (Tech Stack)

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (Hosted on Cloudflare).
- **Backend/Orchestration**: [n8n](https://n8n.io/) (Self-hosted on Hugging Face).
- **AI Model**: Groq (`openai/gpt-oss-20b`) / DeepSeek.
- **Database**: Prisma Postgres (لحفظ سجل المحادثات).

## ⚙️ كيفية التشغيل والتخصيص (How to Setup)

إذا كنت تريد استخدام هذا المشروع أو نسخه، اتبع الخطوات التالية:

1. **استنساخ المستودع (Clone the repo)**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
