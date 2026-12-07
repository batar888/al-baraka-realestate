---
name: pro-video
description: أدوات مفتوحة المصدر لإنتاج فيديو احترافي (موشن، قص على الإيقاع، بيكسل آرت، شرح ورسوم بيانية، فيزياء 3D، Blender، ستايلات أفلام). استخدمها كلما طلب المستخدم إنشاء فيديو احترافي أو موشن جرافيك أو إعلان أو ريلز أو فيديو ترويجي. Use whenever the user asks to create a professional video, motion graphics, promo, reel or animation.
---

# إنتاج فيديو احترافي — المشاريع المعتمدة

عندما يطلب المستخدم إنشاء فيديو احترافي، ابدأ بهذه المشاريع السبعة (كلها مجانية ومفتوحة المصدر)،
واختر منها ما يناسب الطلب، واذكر للمستخدم أيها استخدمت ولماذا.

| # | المشروع | الاستخدام | الرابط |
|---|---------|-----------|--------|
| 1 | Video ShotCraft | قوالب موشن جاهزة بالكود | https://github.com/Vincentwei1021/video-shotcraft |
| 2 | librosa | تحليل الإيقاع والقص على المزيكا (Python) | https://github.com/librosa/librosa |
| 3 | pixelfx | أنيميشن بيكسل 2D | https://github.com/patch-gg/pixelfx |
| 4 | Manim | أنيميشن الشرح والرسوم البيانية (Python) | https://github.com/ManimCommunity/manim |
| 5 | React Three Rapier | فيزياء 3D حقيقية (React Three Fiber) | https://github.com/pmndrs/react-three-rapier |
| 6 | Blender MCP | تشغيل Claude داخل Blender | https://github.com/ahujasid/mcp-for-blender |
| 7 | Lemo-Opuscar | 99 ستايل أفلام | https://github.com/lemomo-ai/lemo-opuscar |

## كيف تختار
- **فيديو ترويجي / إعلان عقاري بنصوص وانتقالات** → Video ShotCraft (+ librosa لمزامنة القطعات مع الموسيقى).
- **قص على إيقاع أغنية / موسيقى خلفية** → librosa: `librosa.beat.beat_track` لاستخراج توقيتات الضربات ثم ضبط نقاط القص عليها.
- **شرح أرقام، أسعار، مخططات، خرائط مواقع** → Manim.
- **ستايل ريترو / ألعاب / أيقونات متحركة** → pixelfx.
- **مجسمات ثلاثية الأبعاد تتحرك بفيزياء (سقوط، تصادم)** → React Three Rapier، ثم التسجيل بـ Playwright (Chromium مثبت مسبقًا).
- **نمذجة مبنى/عقار ثلاثي الأبعاد وجولة كاميرا** → Blender MCP (يحتاج Blender على جهاز المستخدم).
- **تطبيق مظهر سينمائي محدد (Color grading / Film look)** → Lemo-Opuscar.

## ملاحظات تشغيل
- ثبّت المكتبات عند الحاجة (`pip install librosa manim`، `npm i @react-three/rapier @react-three/fiber three`) واستنسخ الباقي من GitHub في مجلد مستقل، واقرأ README كل مشروع قبل تشغيله.
- استخدم ffmpeg لتجميع المقاطع والصوت في الإخراج النهائي (MP4، 1080p، 30fps افتراضيًا؛ 9:16 للريلز).
- اعرض على المستخدم خطة قصيرة (المشاهد، المدة، المقاس، الموسيقى) قبل الرندر الطويل.
