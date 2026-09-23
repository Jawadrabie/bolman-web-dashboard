# 🚌 Bolman Web Dashboard

<div dir="rtl">

لوحة تحكم ويب احترافية لإدارة عمليات شركات النقل بين المحافظات (نظام "بولمان") — تشمل لوحة **النظام العام** ولوحة **الشركات**، مع دعم الحجوزات، المقاعد، تذاكر QR، المحافظ الإلكترونية، والإشعارات.

</div>

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%7C%20DB%20%7C%20RPC-3ECF8E?logo=supabase&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-06B6D4?logo=tailwindcss&logoColor=white)

---

## نظرة عامة | Overview

<div dir="rtl">

**Bolman Web Dashboard** هو تطبيق ويب (React + TypeScript) يُشكّل واجهة الإدارة الرئيسية لمنظومة بولمان لنقل الركاب بين المحافظات. يوفّر التطبيق تجربة إدارية كاملة لطرفين:

- **لوحة النظام (System)**: لفريق التشغيل العام — إدارة الشركات، المستخدمين، الصلاحيات، والمراقبة العامة.
- **لوحة الشركة (Company)**: لكل شركة نقل — إدارة الرحلات، الحافلات، السائقين، الحجوزات، المقاعد، المحافظ، وسجلات المسح (QR).

</div>

A React + TypeScript admin dashboard powering intercity bus operations — a **System** panel for platform operators and a **Company** panel for individual transport companies, covering trips, seats, bookings, QR ticketing, wallets, and notifications.

---

## المزايا الرئيسية

- 🔐 **مصادقة وصلاحيات**: Supabase Auth مع أدوار متعددة (super admin / system staff / company owner / company staff) ونظام صفوف محمي عبر RLS.
- 🚏 **إدارة الرحلات والمقاعد**: تتبّع حالة المقاعد لحظيًا وتأكيد الحجوزات عبر RPC آمنة (`get_seats_status`, `lock_seats`).
- 🎫 **تذاكر QR**: توليد ومسح تذاكر QR مرتبطة بالحجز والرحلة (`scan_ticket_qr`).
- 💳 **محفظة إلكترونية**: حجز وتأكيد الدفع عبر المحفظة أو الدفع النقدي في المكتب.
- 🔔 **إشعارات**: تكامل Firebase Cloud Messaging لإشعارات الرحلات والحجوزات.
- 🌍 **تعدد لغات + RTL/LTR**: عربي/إنكليزي بالكامل مع دعم اتجاه الكتابة.
- 🌗 **وضع ليلي/نهاري**: هوية بصرية بنفسجي + Mint Green قابلة للتخصيص عبر Tailwind.
- 📊 **تقارير ولوحات مؤشرات (KPIs)**: إحصاءات مجمّعة للشركات والرحلات عبر Supabase RPC.

---

## التقنيات المستخدمة | Tech Stack

| الطبقة | التقنية |
|---|---|
| الواجهة | React 18 + TypeScript + Vite |
| التنسيق | Tailwind CSS |
| إدارة بيانات السيرفر | TanStack Query |
| إدارة الحالة المحلية | Zustand (اللغة، الثيم، حالة الواجهة) |
| الخلفية (Backend) | Supabase (PostgreSQL + Auth + RLS + Edge Functions) |
| الإشعارات | Firebase Cloud Messaging |
| النماذج والتحقق | React Hook Form + Zod |
| الرسوم البيانية | Recharts |
| التوجيه | React Router v7 |

---

## بنية المشروع

```
src/
├── app/               # نقطة الدخول والتوجيه الرئيسي
├── components/        # عناصر واجهة مشتركة (ui, layout, booking, dashboard...)
├── features/
│   ├── auth/          # تسجيل الدخول، استعادة كلمة المرور
│   ├── system/        # صفحات لوحة النظام العام
│   ├── company/       # صفحات لوحة الشركة (رحلات، حجوزات، محافظ...)
│   └── common/        # صفحات مشتركة
├── hooks/              # TanStack Query hooks
├── services/           # طبقة الاتصال مع Supabase و RPC
├── stores/             # Zustand (useUiStore: لغة/ثيم/قائمة)
├── i18n/               # ملفات الترجمة (ar / en)
├── lib/                # إعداد عميل Supabase وأدوات مساعدة
└── types/              # أنواع TypeScript المشتركة

supabase/
├── migrations/         # ملفات هجرة قاعدة البيانات (SQL)
└── functions/          # Edge Functions (admin-create-user, send-trip-notification...)
```

---

## البدء السريع | Getting Started

### المتطلبات

- Node.js 18+ و npm
- مشروع [Supabase](https://supabase.com) (URL + Anon Key)
- مشروع Firebase (اختياري — للإشعارات)

### التثبيت والتشغيل

```bash
git clone https://github.com/Jawadrabie/bolman_web_dashboard.git
cd bolman_web_dashboard
npm install
cp .env.example .env
# عدّل ملف .env وضع فيه قيمك الخاصة بـ Supabase و Firebase
npm run dev
```

### متغيرات البيئة (`.env`)

| المتغير | الوصف |
|---|---|
| `VITE_SUPABASE_URL` | رابط مشروع Supabase |
| `VITE_SUPABASE_ANON_KEY` | المفتاح العام (anon key) لمشروع Supabase |
| `VITE_FIREBASE_*` | إعدادات مشروع Firebase (لتفعيل إشعارات FCM) |

> ⚠️ **لا تشارك أبدًا** `service_role key` الخاص بـ Supabase داخل الواجهة الأمامية أو أي ملف يُرفع للمستودع. العمليات الحساسة تُنفَّذ فقط عبر Supabase Edge Functions.

### أوامر npm المتاحة

| الأمر | الوصف |
|---|---|
| `npm run dev` | تشغيل بيئة التطوير |
| `npm run build` | بناء نسخة الإنتاج |
| `npm run preview` | معاينة نسخة البناء محليًا |
| `npm run lint` | فحص الكود عبر ESLint |

---

## إعداد قاعدة البيانات (Supabase)

1. اربط المشروع بـ Supabase CLI وطبّق ملفات الهجرة الموجودة في [`supabase/migrations`](supabase/migrations):
   ```bash
   supabase link --project-ref <YOUR_PROJECT_REF>
   supabase db push
   ```
2. انشر Edge Functions التالية عند الحاجة لإنشاء/تعديل حسابات المستخدمين من الداشبورد:
   ```bash
   supabase functions deploy admin-create-user
   supabase functions deploy admin-update-user-status
   supabase functions deploy create-company-with-owner
   supabase functions deploy send-trip-notification
   ```
3. تأكد من تفعيل **Row Level Security (RLS)** على جميع الجداول الحساسة — العمليات الحرجة (الحجز، المقاعد، QR) تمر عبر دوال RPC معرّفة داخل قاعدة البيانات:
   - `get_seats_status`, `lock_seats`
   - `confirm_wallet_booking`, `confirm_office_cash_booking`
   - `scan_ticket_qr`

> **ملاحظة:** لا تُخزَّن كلمة المرور في جدول `public.users` — مصدر الحسابات الرسمي هو Supabase Auth حصرًا.

---

## الترخيص

هذا المشروع خاص وجميع الحقوق محفوظة لصاحب المشروع، ما لم يُذكر خلاف ذلك.

---

<div dir="rtl" align="center">

صُنع بـ 💜 لمنظومة بولمان للنقل بين المحافظات

</div>
