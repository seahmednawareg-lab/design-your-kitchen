# صمّم مطبخك بالكلام — Design Your Kitchen

فيجوالايزر مطابخ: صمّم مطبخك بالكلام والاختيارات، شوف المخطط والمنظر ثلاثي الأبعاد وجدول الورشة، وصدّر التصميم لحاسبة المطابخ.

Kitchen visualizer: design your kitchen by words and choices, see the plan, the 3D view and the workshop table, then export the design to the kitchen calculator.

## الموقع الحي — Live site

https://ahmednawaregse-prog.github.io/design-your-kitchen/

## الاستخدام — How to use

1. افتح الموقع واختار نموذج جاهز (30 نموذج) أو ابدأ من الصفر.
2. اكتب مقاسات الحيطان، واختار الأجهزة (حوض، بوتوجاز، تلاجة…) وأماكنها.
3. راجع لوحة الفحص وجدول الورشة، وبعدين «تصدير للحاسبة».
4. الملف اللي بينزل (`schema 2` JSON) بيتستورد في حاسبة المطابخ كمشروع جديد.

1. Open the site and pick one of the 30 presets, or start from scratch.
2. Enter wall lengths, pick the appliances (sink, stove, fridge…) and their positions.
3. Check the design-check panel and the workshop table, then «تصدير للحاسبة» (Export to calculator).
4. The downloaded `schema 2` JSON imports into the kitchen calculator as a new project.

## الملفات — Files

- `index.html` — التطبيق كله في ملف واحد ثابت، من غير أي خطوة بناء.
  The whole app in one static file, no build step.

## ملاحظات — Notes

- موبايل أولًا؛ كل الأزرار 44px على الأقل.
- القياسات بالسنتيمتر ومن طرف الحيطة، والمسافات مطلقة.
- الألوان للعرض بس ومبتسافرش مع التصدير.
- Mobile-first; all buttons at least 44px.
- Measurements in cm, from the wall end, absolute distances.
- Colors are display-only and do not travel with the export.
