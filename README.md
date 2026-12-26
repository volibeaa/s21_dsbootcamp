# School 21 · Bootcamp — o‘rnatish

8 haftalik PDF roadmap asosidagi sayt. Avvalgi 37 haftalik roadmap ma’lumotlari yangi jadvallardan ajratilgan; ularni o‘chirish yoki ko‘chirish shart emas.

## 1. Supabase

1. Avvalgi Supabase loyihangizni oching: https://supabase.com/dashboard/project/xufcadjphxnqgqcdaoxz
2. SQL Editor → New query → bootcamp-setup.sql faylidagi barcha SQL kodni joylashtiring → Run.
3. SQL yangi bootcamp_profiles, bootcamp_progress va bootcamp_reports jadvallarini, private bootcamp-reports bucketini va xavfsizlik siyosatlarini yaratadi. Eski progress/reviews ma’lumotlarini o‘zgartirmaydi.
4. Authentication → Providers → Google faol bo‘lishi kerak. Google Auth Platform’dagi Web application Client ID va Client Secret Supabase'da saqlanadi; secret GitHub’ga qo‘yilmaydi.
5. Google Cloud’dagi Authorized JavaScript origins: https://selina-bf.github.io
6. Google Cloud’dagi Authorized redirect URIs: https://xufcadjphxnqgqcdaoxz.supabase.co/auth/v1/callback
7. Supabase Authentication → URL Configuration:
   - Site URL: https://selina-bf.github.io/bioinformatics/
   - Redirect URLs ga https://selina-bf.github.io/bioinformatics/ ni qo‘shing.
   - Agar boshqa sahifa nomi ostida ishlatsangiz, uning aniq URL’ini ham qo‘shing.
8. Google Auth Platform Testing rejimida bo‘lsa, faqat test users kiradi. Mo‘ljallangan talabalarga ruxsat berilishini tekshiring.

## 2. GitHub Pages

- https://github.com/selina-bf/bioinformatics repozitoriyini oching.
- Yangilangan bootcamp-index.html faylini index.html nomi bilan joylashtiring. Avval eski index.html faylidan nusxa oling. Agar eski saytni saqlamoqchi bo‘lsangiz, bootcamp-index.html nomi bilan alohida joylashtiring va uning URL’ini Supabase redirect allowlist’ga qo‘shing.
- GitHub Pages deploy yakunlangandan keyin saytni oching.
- Bu frontend avvalgi loyihaning Supabase publishable kalitidan foydalanadi; service-role key kerak emas.

## 3. Talaba uchun

Google bilan kirish → School 21 nickname (unikal) → boshlash sanasini tanlash.
56 kunlik kalendar: tanlangan start sana 1-kun, 55 kun keyingi sana 8-haftaning oxiri.
Boshlash sanasi birinchi loyihani belgilashdan oldin o‘zgartirilishi mumkin.

Hafta ichida DSB loyihalari tartib bilan ochiladi. Barcha loyihalarni bajardim deb belgilagandan keyin talaba bitta haftalik hisobot faylini yuboradi (PDF, DOCX, TXT, MD, 10 MB gacha).
Tekshiruv paytida keyingi hafta ochilmaydi. Buddy qabul qilsa keyingi hafta ochiladi.
Rad etsa sabab ko‘rsatiladi; Qaytadan boshlash tugmasi shu haftadagi loyiha belgilari sonini 0 ga qaytaradi, eski hisobotni tarixda saqlaydi. Qayta ishlagandan so‘ng yangi hisobot topshiriladi.

## 4. Buddy uchun

Faqat farangizabobodostova5@gmail.com tasdiqlangan Google hisobi buddy paneliga kiradi. GitHub akkauntingiz bobodostovafarangiza@gmail.com bo‘lib qolishi mumkin; GitHub emaili sayt ichidagi rolga ta’sir qilmaydi.
Talabalar nickname, ism, email, boshlash/yakun sanasi, progress va hisobot holati bo‘yicha ko‘rinadi.
Talabani tanlab, haftasini bosing. Faylni ko‘rish yoki yuklab olish, savol-javob o‘tkazish, izoh yozish, qabul qilish yoki rad etish mumkin. DOCX faylli hisobot yuklab olinadi, boshqa formatlar brauzerda ochilishi mumkin. Rad etish sababini yozish majburiy. Qabul qilishdan oldin savol-javob katagini belgilang.
Natijalarni Yangilash orqali qayta yuklang.

## 5. Jonli tekshiruv

- Buddy hisobini va boshqa Google talabasi hisobini alohida brauzer profillarida tekshiring.
- Talaba ro‘yxatdan o‘tganda buddy ro‘yxatida nickname ko‘rinishi kerak.
- 1-hafta DSB1 belgilanmasdan DSB2 bajarilgan deb belgilab bo‘lmasin.
- DSB1/DSB2 tugaguncha fayl yuborish yopiq bo‘lsin.
- Fayl yuborilishi bilan 2-hafta yopiq qolsin.
- Buddy hisobotni ko‘rsin, rad etsin. Talaba Yangilash tugmasini bosib rad sababini ko‘rsin, qayta boshlasin, yangi fayl topshirsin.
- Buddy qabul qilsa 2-hafta ochilsin.
- Talaba boshqa talaba hisobotini va buddy panelini ko‘rmasligi kerak.
- RLS va RPC himoyasini jonli Supabase’da tekshiring.

## Muhim

- Nickname takrorlanmaydi, lekin School 21 akkaunti bilan avtomatik tasdiqlanmaydi; buddy nickname to‘g‘riligini tekshiradi.
- Loyiha bajarilganini talaba o‘zi belgilaydi. O‘zlashtirish deb hisoblash uchun buddy haftalik faylni va savol-javobni tasdiqlashi kerak.
- Kalendar reja muddatlarini ko‘rsatadi; hafta ochilishi muddat emas, oldingi buddy tasdig‘iga bog‘liq.
- Brauzer interfeysining holatlari va asosiy jarayonlar mahalliy maketli Supabase testida tekshirildi. Jonli Google OAuth, RLS va Storage bu muhitdan sinovdan o‘tkazilmadi.
- Har qanday boshqa Google foydalanuvchisi ro‘yxatdan o‘ta oladi; faqat mo‘ljallangan cohortga kirishni cheklash uchun taklif yoki nickname allowlist kerak bo‘lsa, alohida qo‘shish lozim.
