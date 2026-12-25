# ليلـو ستور — ملاحظات على النسخة الجديدة

## الملفات
ارفع المجلد كما هو (نفس أسماء الملفات):

- `index.html` — الصفحة (نفس اسم الملف القديم، تُرفع بدل القديم)
- `products.json` — المنتجات (نفس الملف، لم يتغيّر)
- `kohl.jpg` و `blooming-peach.jpg` و `lush-melody.jpg` و `magical-melon.jpg` و `mystery-charm.jpg` و `be-myself.jpg` و `vacation-caffeine-serum.jpg` — صور المنتجات (لم تتغيّر)

مهم: `products.json` والصور لازم يكونوا جانب `index.html` في نفس المجلد، لأن الصفحة بتقرأ منهم.

## اللي اتغيّر

**الهيدر** — بقى ثابت (sticky) وهو ماسك: اسم المتجر، بحث، المفضلة، السلة مع عدد القطع اللي جوّاها، وزر اللغة EN. شلت الزحمة اللي كانت حواليهم.

**المنتجات** — على الموبايل بقوا شبكة عمودين (2 × 2) بصور أكبر: صورة، اسم، الحجم، السعر، وزر إضافة للسلة. من التابلت وطالع بقوا 3 أعمدة. بدل الكروت العريضة الطويلة.

**السلة** — بقت لوحة واحدة بسيطة زي الأول: القطع (صورة، اسم، حجم، الكمية +/−، إزالة)، تغليف هدايا، شريط الشحن المجاني، والمجموع الفرعي. وزرار واحد بيفتح واتساب على **01014504354** وفيه الطلب: كل منتج وحجمه وكميته وسعره وإجمالي السطر، والإجمالي الكلي، وتغليف الهدايا لو مختار. وتحته سطر بيقول إن الطلب والدفع بيتأكدوا على واتساب.

مفيش خطوات، ومفيش خانات اسم أو موبايل أو عنوان. العنوان وبيانات التوصيل بيتكتبوا في الشات نفسه على واتساب.

**التواصل** — بلوك قصير تحت: واتساب 01014504354، وإنستجرام ورقم تليفون تاني (مستنيين منك).

**الشكل** — نفس الألوان (الروز الهادي) والكروت الدائرية، بس أهدى: مسافات أوسع ومتوحّدة، وترتيب واحد للخطوط. عربي RTL افتراضي، وزر EN شغّال.

## اللي سيبته زي ما هو (مش اتشال حاجة)

البحث، فلتر الأقسام، الترتيب، المفضلة، صفحة المنتج مع منتجات مشابهة، مساعد ليلو (الاقتراحات)، التقييمات، وتجربة اللون (try-on) — كلهم موجودين وشغّالين.

## محتاج منك حاجتين

1. لينك إنستجرام.
2. رقم التليفون التاني.

دول موجودين في `index.html` كـ placeholders مكتوب عليهم "يُضاف قريبًا"، ومعلّمين بكومنت `<!-- PLACEHOLDER -->` عشان يبانوا بسهولة لما تبعتهولي.

---

## English summary

Rewrote `index.html` (same filename, self-contained CSS/JS) with the same `products.json` and product photos.

Kept: sticky header (name, search, favourites, cart count, EN toggle), 2-column product grid on phones / 3 columns from tablet up, calm rose spacing, and every existing feature (search, category filter, sort, favourites, product detail with similar products, recommender, reviews, try-on).

Cart is one simple panel again, like the original: photo, name, size, quantity +/-, remove, subtotal, gift-wrap toggle, free-shipping meter, and a single WhatsApp button to 201014504354 carrying the full order (product, size, quantity, unit price, line total, order total, gift wrap if chosen). A plain line under the button says the order and payment are confirmed on WhatsApp. No steps, no progress row, no name/mobile/address fields anywhere; delivery details are typed in the WhatsApp chat itself.

Placeholders still open: Instagram link and a second phone number (`<!-- PLACEHOLDER -->`, ids `help-instagram` / `help-phone`).
