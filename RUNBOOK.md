# مهنة — تشغيل يومي (11:30 القاهرة)

المستودع: Offer24/mahna · الصفحة: https://offer24.github.io/mahna/
كود البناء مستقل تمامًا عن qanas-jobs (مفيش import ولا CSS مشترك).

## الخطوات
1. `python3 - <<'PY'` يقرأ `keywords.json` ويولّد استعلامات اليوم (مرادفات متغيرة كل يوم: بدّل الترتيب/اختر ٣-٤ مرادفات لكل خانة + صيغة وظيفة).
2. لكل استعلام: `tools web_search --query ... --limit 15 --json --async <id>` ثم `tools async wait`.
3. انسخ نتائج البحث إلى `raw/search_<id>.json` (عن طريق `tools workspace put`).
4. `python3 harvest.py` → `data/candidates.json` + `data/yield.json` (حصيلة كل كلمة مفتاحية).
5. جيب الصفحات:
   - mostaql / freelancer / peopleperhour: curl في صندوق العمل (سريع).
   - wuzzuf / bayt / indeed / linkedin / tanqeeb: `tools web_fetch --url` (curl بياخد 403).
   حفظ في `raw/pages/one_<key>.txt`.
6. `python3 parse.py` → `data/parsed.json` (راتب، مدينة، دوام جزئي، ميزانية، ليدجر).
7. `python3 build.py` → `site/`.
8. انشر: rsync → deploy/ → git init/add/commit → push -f بـ token الخزنة → انتظر ~45 ثانية.
9. تحقق: curl 200 + عدد الكروت + صفر «كنت يريد»-شبه أخطاء + سكرين 360/390/576.
10. ابعت تقرير تليجرام (1134801957، رد على 103581683) — لو البوت رجّع 400 (الشات مش مفتوح) ابعت النص لـ main.

## قواعد ثابتة
- كل بند بلينك مباشر للإعلان، ومفيش بند من غير لينك متحقَّق.
- الراتب: ١٥٬٠٠٠+ = «مؤهل»، غير معلن = قسم منفصل. ممنوع تخمين رقم.
- الليدجر (`data/ledger.json`) يمنع تكرار النشر عبر الأيام؛ «جديد» = أول ظهور النهاردة.
- ممنوع أي تواصل مع أصحاب العمل أو تسجيل في أي موقع — قراءة فقط.
