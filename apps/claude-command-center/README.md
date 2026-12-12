# مركز قيادة Claude — Claude Command Center

مكتبة برومبتات شخصية لـ Claude، بالعربية، في ملف HTML واحد.
A personal Claude prompt library in Arabic, as a single HTML file.

## الميزات
- احفظ برومبتاتك المجربة مع بحث وتصنيفات ومفضلة وعدّاد استخدام.
- متغيرات مثل `{الموضوع}` تظهر كخانات تعبّئها قبل النسخ، مع تظليل الناقص منها.
- **شغّله هنا مع Claude** و**حسّن مع Claude**: يعيد صياغة البرومبت بأسلوب Anthropic ويحافظ على المتغيرات.
- تصدير أي برومبت كمهارة `SKILL.md` لـ Claude Code.
- 10 قوالب جاهزة، ونسخ احتياطي واستيراد JSON، وتراجع بعد الحذف.
- متغيرات بقيمة افتراضية `{النبرة=رسمية}` وقوائم اختيار `{المنصة|إكس|لينكدإن}`.
- سجل نسخ لكل برومبت مع عرض الفرق والاستعادة.
- بحث سريع `Ctrl+K`، وزر «افتح في Claude» يفتح claude.ai والبرومبت جاهز.
- مولّد برومبت من وصف المهمة، ومقارنة نتيجة الأصلي والمحسّن جنباً إلى جنب، وأسئلة متابعة بعد التشغيل.

## التشغيل
- **داخل claude.ai** (كـ Artifact): الحفظ في حسابك، وأزرار Claude والتنزيل تعمل.
- **محلياً**: افتح `index.html` في أي متصفح. تُحفظ المكتبة في المتصفح (localStorage)، وتختفي أزرار Claude لأنها تحتاج بيئة claude.ai.

## Features
- Save prompts with search, categories, favorites and usage counts.
- `{variables}` become input fields; unfilled ones are highlighted.
- Run a prompt or have Claude rewrite it (only inside claude.ai artifacts).
- Export any prompt as a Claude Code `SKILL.md`.
- 10 starter templates, JSON backup/import, undo on delete.

Open `index.html` locally to use it with browser storage.
