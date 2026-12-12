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
- **داخل claude.ai** (كـ Artifact): الحفظ في حسابك، وكل أزرار Claude تعمل مباشرة داخل التطبيق.
- **كموقع مستقل** (GitHub Pages أو أي متصفح): يعمل على أي جوال أو متصفح، والمكتبة تُحفظ في المتصفح. «حسّن» و«أنشئ» يفتحان Claude والطلب مكتوب فيه، ثم تلصق الرد في التطبيق لترى الفرق وتحفظ.

### على iPhone بنظام أقدم من iOS 26
Claude لا يفتح الـ Artifacts الخاصة في Safari قبل iOS 26. استخدم النسخة المستقلة:
1. في GitHub: Settings ← Pages ← Source: **Deploy from a branch** ← الفرع **main** والمجلد **/ (root)** ← Save.
2. افتح `https://<اسم-المستخدم>.github.io/awesome-ai-agent-tools/apps/claude-command-center/`
3. في Safari: زر المشاركة ← **إضافة إلى الشاشة الرئيسية**، فيصير له أيقونة ويفتح كتطبيق.

## Features
- Save prompts with search, categories, favorites and usage counts.
- `{variables}` become input fields; unfilled ones are highlighted.
- Run a prompt or have Claude rewrite it (only inside claude.ai artifacts).
- Export any prompt as a Claude Code `SKILL.md`.
- 10 starter templates, JSON backup/import, undo on delete.

Open `index.html` locally or on GitHub Pages to use it with browser storage. Outside claude.ai, "Improve" and "Generate" open Claude with the request filled in, and you paste the reply back. It can be added to the iPhone Home Screen.
