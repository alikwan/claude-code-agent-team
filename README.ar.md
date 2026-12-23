<!-- Translated from README.md @ v0.2.0 + README redesign (2026-11-12). English is canonical — لا تُحرّر هذا الملف دون مزامنة الأصل الإنجليزي -->

<a id="readme-top"></a>

<div align="center">

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="فريق وكلاء Claude Code — منهجية تسليم متعددة الوكلاء مجرّبة في الإنتاج. توافق أنت عند بوابتين؛ ومنسّق team-lead، المالك الوحيد لـ git، يقود متخصصين يبنون ويراجعون ويوصّلون ويوثّقون. أكثر من 200 إصدار إنتاجي، 9 وكلاء متخصصين، 6 مراحل، بوابتا موافقة بشرية، 4 نقاط commit تفتيشية.">
</picture>
</p>

</div>

<div align="center" dir="rtl">

**حوِّل Claude Code إلى فريق تطوير برمجيات متكامل ومنسّق.**<br>
تسعة وكلاء متخصصين (Sub-agents)، خط تسليم من ست مراحل، ذاكرة للوكلاء، وبروتوكولات مراجعة —
مستخلصة من نظام إنتاجي حقيقي شحن **أكثر من 200 إصدار** بهذه الطريقة.

[**البدء السريع**](#البدء-السريع) &nbsp;·&nbsp;
[**كيف يعمل**](#كيف-يعمل) &nbsp;·&nbsp;
[**المزايا**](#المزايا) &nbsp;·&nbsp;
[**الفريق**](#الفريق) &nbsp;·&nbsp;
[**نظرة عامة على المنهجية**](docs/ar/playbook-overview.ar.md) &nbsp;·&nbsp;
[**الأسئلة الشائعة**](#الأسئلة-الشائعة) &nbsp;·&nbsp;
[**Read in English**](README.md)

[![verify](https://github.com/alikwan/claude-code-agent-team/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/alikwan/claude-code-agent-team/actions/workflows/verify.yml)
[![Made for Claude Code](assets/badges/badge-claude.svg)](https://docs.anthropic.com/en/docs/claude-code)
[![Docs — EN | AR](assets/badges/badge-docs.svg)](README.md)
[![PRs welcome](assets/badges/badge-prs.svg)](CONTRIBUTING.md)
[![License: MIT](assets/badges/badge-license.svg)](LICENSE)

</div>

<div dir="rtl">

> **لستَ بحاجة لأن تكون متخصصًا لتبني برمجيات حقيقية — بل أن تقود فريقًا يجيدها.**
> هذا الدليل هو ذلك الفريق، والانضباط الذي يُبقيه صادقًا.
>
> — أكثر من 200 إصدار إنتاجي &nbsp;·&nbsp; شخص واحد &nbsp;·&nbsp; 9 وكلاء &nbsp;·&nbsp; منصة حيّة «عربية أولًا» (Arabic-first)

دليل منهجي (playbook) مجرّب في الإنتاج لتطوير البرمجيات متعدد الوكلاء داخل Claude Code. منسّقٌ من نوع `team-lead` يقود وكلاء الـ backend والـ frontend والـ QA والتكامل والمراجعة الأمنية ومراجعة الـ migrations وتصميم واجهات الاستخدام والتوثيق عبر خط أنابيب من ست مراحل، بنقاط commit تفتيشية وبروتوكولات أحكام (verdicts) صارمة. يراكم الوكلاء معرفتهم في نظام ذاكرة مستقل لكل وكيل، وتغذّي الأخطاء المتكررة مكتبةَ أنماط، وتحافظ prompts الروتينات الدورية على الجودة من الانحراف مع الزمن. يتضمن المستودع قالب «دستور» `CLAUDE.md`، وmeta-prompt يولّد دستورًا خاصًا بمشروعك، ومثالًا تطبيقيًا كاملًا بـ Laravel + React — وكل شيء موثّق بالإنجليزية والعربية معًا.

## كيف يعمل

جلسة واحدة — **المنسّق** — تقرأ دستور مشروعك، وتعرض عليك خطة، وتنتظر موافقتك، ثم تقود العمل عبر ست مراحل باستدعاء وكلاء متخصصين. كل مُراجِع ينتهي بحكم يتفرّع عليه المنسّق، وكل مرحلة تترك خلفها commit يمكنك فحصه أو التراجع إليه.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="مخطط خط الأنابيب ذي المراحل الست: منسّق team-lead يقود مراحل التخطيط والبناء المتوازي والمراجعة والتكامل والإصدار والتوثيق ثم التسليم — مع بوابتي موافقة بشرية (G1 للخطة، G2 للإصدار)، وأربع نقاط commit تفتيشية (A–D)، والسلاسل النصية الدقيقة للأحكام التي يُصدرها كل مُراجِع">
</picture>
</p>

ثلاث أفكار تحمل الثقل كله. إن لم تتذكر شيئًا من هذا المستودع فتذكر هذه الثلاث — والمنطق الكامل في [playbook/00-overview.md](playbook/00-overview.md) (EN).

<table dir="rtl">
<tr>
<td width="33%" valign="top">

`01` **مالك&nbsp;واحد&nbsp;لـ&nbsp;git**

المنسّق وحده يشغّل `git`/`gh`؛ تحدث الـ commits عند أربع نقاط تفتيشية مُسمّاة. تصبح تعارضات الدمج بين الوكلاء مستحيلة بنيويًا، ويبقى التاريخ واضحًا.

</td>
<td width="33%" valign="top">

`02` **الأحكام&nbsp;عقود،&nbsp;لا&nbsp;نثر**

كل مُراجِع ينتهي بسلسلة نصية دقيقة (`QA APPROVED ✅`) يتفرّع عليها المنسّق — فـ«يبدو جيدًا في مجمله»، ذلك الإخفاق الناعم المعتاد للذكاء الاصطناعي حين يراجع نفسه، ليس ناتجًا ممكنًا.

</td>
<td width="33%" valign="top">

`03` **القضاة&nbsp;لا&nbsp;يُمسكون&nbsp;أقلامًا**

المُراجِعون بلا أدوات كتابة؛ والوكيل الوحيد الذي *يستطيع* الكتابة أثناء التحقق لا يُصدر أحكامًا. فصل الحكم عن الإصلاح هو ما يجعل للموافقة معنى.

</td>
</tr>
</table>

</div>

> [!NOTE]
> **ليس كل تغيير بحاجة إلى ست مراحل.** الإصلاح الصغير الذي يستوفي كل بنود قائمة أهلية صارمة يسلك **مسار الـ hotfix** ذا المراحل الثلاث — خطة ← بناء + مراجعة ← توثيق + تسليم. الآليات الكاملة: [playbook/01-pipeline.md](playbook/01-pipeline.md) (EN) — وتتوفر [نظرة عامة على فصول الـ playbook بالعربية](docs/ar/playbook-overview.ar.md).

<div dir="rtl">

## المزايا

<table dir="rtl">
<tr>
<td width="33%" valign="top">

<img src="assets/features/team.svg" width="40" height="40" alt="">

**تسعة&nbsp;وكلاء&nbsp;محدَّدو&nbsp;الصلاحيات**<br>
منسّق، وبنّاؤون يعملون بالتوازي، وقضاة للقراءة فقط، ووكيل توصيل، ومدقّق توثيق — كلٌّ منهم ملف Sub-agent جاهز بأدواته وفئة نموذجه وصيغة تقريره الحرفية. [`agents/`](agents/) (EN)

</td>
<td width="33%" valign="top">

<img src="assets/features/memory.svg" width="40" height="40" alt="">

**ذاكرة&nbsp;دائمة&nbsp;للوكلاء**<br>
دفتر صغير خاضع لإدارة الإصدارات لكل وكيل: يُقرأ عند بدء الجلسة ويُلحَق به قبل نهايتها. بعد ستة أشهر تصير ذاكرة الـ QA خريطة دقيقة للمواضع التي تلدغ فيها قاعدة الكود. [الفصل 06](playbook/06-memory-system.md) (EN)

</td>
<td width="33%" valign="top">

<img src="assets/features/patterns.svg" width="40" height="40" alt="">

**أنماط&nbsp;الأخطاء&nbsp;+&nbsp;فحوص «الميزات&nbsp;الشبح»**<br>
خمسة أنماط إخفاق متكررة مستخلصة من نحو 30 عائق مراجعة حقيقيًا، وثماني وصفات grep تلتقط الميزات المبنية غير الموصولة. [الفصلان 04](playbook/04-bug-patterns.md) · [05](playbook/05-phantom-checks.md) (EN)

</td>
</tr>
</table>

<table dir="rtl">
<tr>
<td width="33%" valign="top">

<img src="assets/features/routines.svg" width="40" height="40" alt="">

**روتينات&nbsp;مراجعة&nbsp;دورية**<br>
prompts مجدولة تمسح ما لا تراه مراجعة التغيير الواحد: مراجعة كود يومية، ومسح للأنماط المتكررة، ومسح أمني رباعي الأسطح. [`prompts/`](prompts/) (EN)

</td>
<td width="33%" valign="top">

<img src="assets/features/constitution.svg" width="40" height="40" alt="">

**مولِّد&nbsp;دستور&nbsp;المشروع**<br>
meta-prompt يستكشف مستودعك، ويطرح 6 أسئلة كحد أقصى، ثم يكتب `CLAUDE.md` كاملًا. وتغطي القوالب ذاكرة الوكلاء وعقد الـ API وأجسام الـ PR والأذونات والـ CI. [`templates/`](templates/) (EN)

</td>
<td width="33%" valign="top">

<img src="assets/features/levers.svg" width="40" height="40" alt="">

**ضبط&nbsp;التكلفة&nbsp;جزء&nbsp;من&nbsp;التصميم**<br>
مسار hotfix من ثلاث مراحل للإصلاحات الصغيرة، وتدرّج في النماذج يشغّل المراجِعين الإجرائيين على نموذج اقتصادي، ومراجِعون شرطيون لا يُستدعَون إلا حين يستدعيهم الـ diff. [الأسئلة الشائعة](docs/faq.md#how-much-does-a-pipeline-run-cost) (EN)

</td>
</tr>
</table>

## البدء السريع

ثلاث خطوات انسخ-والصق. الشرح الكامل خطوة بخطوة: [**دليل البدء بالعربية**](docs/ar/getting-started.ar.md)

**1 — انسخ قوالب الوكلاء إلى مشروعك:**

<div dir="ltr">

```bash
npx degit alikwan/claude-code-agent-team/agents .claude/agents --force
rm .claude/agents/README.md      # docs, not an agent definition
rm -r .claude/agents/optional    # keep only if you want the optional test-engineer
npx degit alikwan/claude-code-agent-team/templates .claude/pipeline-templates --force
```

</div>

**2 — ولّد دستور مشروعك.** افتح Claude Code في جذر مستودعك والصق الـ meta-prompt من [`templates/generate-your-claude-md.md`](templates/generate-your-claude-md.md) (EN) — سيستكشف مستودعك، ويطرح عليك 6 أسئلة كحد أقصى، ثم يكتب ملف `CLAUDE.md` كاملًا.

**3 — املأ الـ placeholders وشغّل مهمتك الأولى:**

<div dir="ltr">

```bash
# replace the {{PLACEHOLDER}} tokens per docs/placeholders.md, then verify —
# must return nothing (${{ ... }} in CI templates is GitHub Actions syntax, not a placeholder):
grep -rnE '\{\{[A-Z][A-Z0-9_]*\}\}' .claude/ CLAUDE.md

claude --agent team-lead   # the orchestrator IS your main session
                           # (or pick team-lead from the agent selector)
```

</div>

أعطه مهمة حقيقية. سيقرأ دستورك، ويعرض عليك خطة، وينتظر موافقتك، ثم يقود الفريق.

## الفريق

<table dir="rtl">
<tr><th>الوكيل</th><th>المرحلة</th><th>مهمته</th><th>الصلاحية</th><th>الفئة</th></tr>
<tr><td><code>team-lead</code></td><td align="center">1،&nbsp;6</td><td>يخطّط، ينسّق، يملك <b>كل</b> عمليات git، ويفتح الـ PR — وعليه تفويض كل ما عدا ذلك</td><td>git&nbsp;فقط</td><td>قوي</td></tr>
<tr><td><code>ui-ux-designer</code></td><td align="center">1.5</td><td>مواصفات تصميم قبل الكود (اختياري) — واعٍ بواجهات RTL والعربية أولًا</td><td>مواصفات&nbsp;فقط</td><td>قوي</td></tr>
<tr><td><code>backend-dev</code> / <code>frontend-dev</code></td><td align="center">2</td><td>يبنيان بالتوازي وفق عقد API مشترك — ولا يشغّلان git أبدًا</td><td>كتابة&nbsp;الكود</td><td>قوي</td></tr>
<tr><td><code>qa-engineer</code></td><td align="center">3</td><td>يراجع الـ diff، يشغّل الاختبارات والـ lint، ويجرّب المسار فعليًا — القاضي لا يُمسك قلم التصحيح</td><td>قراءة&nbsp;فقط</td><td>قوي</td></tr>
<tr><td><code>security-reviewer</code></td><td align="center">3</td><td>قائمة فحص أمنية من 10 فئات (شرطي)</td><td>قراءة&nbsp;فقط</td><td>سريع</td></tr>
<tr><td><code>migration-reviewer</code></td><td align="center">3</td><td>سلامة migrations قاعدة البيانات (شرطي)</td><td>قراءة&nbsp;فقط</td><td>سريع</td></tr>
<tr><td><code>integration-agent</code></td><td align="center">4</td><td>يكتشف «الميزات الشبح» — المبنية لكن غير الموصولة — ويصلحها؛ يوصّل ولا يُصدر أحكامًا أبدًا</td><td>كتابة&nbsp;الكود</td><td>قوي</td></tr>
<tr><td><code>documentation-agent</code></td><td align="center">5</td><td>تدقيق توثيق مُعطِّل (blocking) — الـ CHANGELOG دائمًا، ولا PR قبل COMPLETE</td><td>التوثيق&nbsp;فقط</td><td>سريع</td></tr>
</table>

ويُضاف وكيل عاشر اختياري، [`test-engineer`](agents/optional/test-engineer.md) (EN)، لدَين الاختبارات المتراكم. لماذا يوجد كل وكيل: [playbook/02-roles.md](playbook/02-roles.md) (EN).

</div>

> [!TIP]
> **لا تحتاج التسعة جميعًا؟** ابدأ بـ**ثلاثة** — المنسّق + بنّاء واحد + `qa-engineer`. يحفظ ذلك الخاصيتين الأهم (التخطيط قبل الكود، والمراجعة المستقلة). أضف `integration-agent` مع اتساع سطح التوصيل، والمراجِعين الشرطيين حين تمتلك قاعدة بيانات وسطح هجوم، و`documentation-agent` حين يصير لديك مستخدمون. مسار النمو الكامل: [playbook/02-roles.md](playbook/02-roles.md#scaling-the-team-down-and-up) (EN).

<div dir="rtl">

## ماذا ستحصل عليه

<table dir="rtl">
<tr><th>الأصل</th><th>المكان</th><th>ما هو</th></tr>
<tr>
  <td><img src="assets/icons/playbook.svg" width="26" height="26" alt=""> <b>الدليل&nbsp;المنهجي&nbsp;(playbook)</b></td>
  <td><a href="playbook/"><code>playbook/</code></a> (EN) — <a href="docs/ar/playbook-overview.ar.md">نظرة عامة بالعربية</a></td>
  <td>المنهجية في 9 فصول: خط الأنابيب، الأدوار، البروتوكولات، أنماط الأخطاء، فحوص «الميزات الشبح»، الذاكرة، الروتينات الدورية، الملاحظات الميدانية</td>
</tr>
<tr>
  <td><img src="assets/icons/agents.svg" width="26" height="26" alt=""> <b>قوالب&nbsp;9&nbsp;وكلاء&nbsp;(+1&nbsp;اختياري)</b></td>
  <td><a href="agents/"><code>agents/</code></a> (EN)</td>
  <td>ملفات Sub-agents جاهزة لـ Claude Code، مُعامَلة بالكامل (parameterized) — انسخ، استبدل القيم، شغّل</td>
</tr>
<tr>
  <td><img src="assets/icons/prompts.svg" width="26" height="26" alt=""> <b>روتينات&nbsp;مراجعة&nbsp;دورية</b></td>
  <td><a href="prompts/"><code>prompts/</code></a> (EN)</td>
  <td>مراجعة كود يومية، مسح للأنماط المتكررة، مسح أمني رباعي الأسطح — جدوِلها وانسَها</td>
</tr>
<tr>
  <td><img src="assets/icons/templates.svg" width="26" height="26" alt=""> <b>قوالب</b></td>
  <td><a href="templates/"><code>templates/</code></a> (EN)</td>
  <td>دستور CLAUDE.md + الـ meta-prompt المولِّد له، ذاكرة الوكلاء، عقد الـ API، أجسام الـ PR، الأذونات، CI</td>
</tr>
<tr>
  <td><img src="assets/icons/examples.svg" width="26" height="26" alt=""> <b>مثال&nbsp;تطبيقي&nbsp;كامل</b></td>
  <td><a href="examples/laravel-react/"><code>examples/laravel-react/</code></a> (EN)</td>
  <td>كل ملف عام مُجسَّدًا لمستودع monorepo يجمع Laravel 12 API + React SPA — بما في ذلك prompts المراجعة الإنتاجية العربية الأصلية</td>
</tr>
<tr>
  <td><img src="assets/icons/docs.svg" width="26" height="26" alt=""> <b>أدلّة&nbsp;الاستخدام</b></td>
  <td><a href="docs/"><code>docs/</code></a> (EN) — <a href="docs/ar/"><code>docs/ar/</code></a></td>
  <td>دليل البدء، سجل الـ placeholders، دراسة الحالة، الأسئلة الشائعة — مع توائم عربية في <code>docs/ar/</code></td>
</tr>
</table>

## لمن هذا المستودع (ولمن ليس له)

</div>

> [!TIP]
> **هذا لك إذا كنت:** تشغّل Claude Code على قاعدة كود حقيقية طويلة العمر — وحدك أو ضمن فريق صغير — وتريد أن تصلك التغييرات التي يبنيها الذكاء الاصطناعي مخطَّطةً ومُراجَعةً ومتكاملةً وموثّقةً ومثبَّتةً بـ commits منضبطة، بدل أن تُرَشّ عشوائيًا في شجرة العمل لديك.

<!-- -->

> [!CAUTION]
> **ليس لك إذا كنت:** تريد سربَ وكلاء مستقلًا بالكامل (انظر CrewAI / AutoGen — رفٌّ مختلف)، أو تستخدم سلسلة أدوات غير Claude Code (*المنهجية* تنتقل، لكن صيغة ملفات الوكلاء لن تنتقل)، أو كان مشروعك تجربةَ عطلة نهاية أسبوع تُرمى لاحقًا، حيث يكلّفك خط أنابيب من 6 مراحل أكثر مما يحميك. راجع [متى *لا* تستخدم خط الأنابيب الكامل](docs/faq.md#when-should-i-not-use-the-full-pipeline) (EN).

<div dir="rtl">

## بمَ يختلف هذا عن مستودعات الوكلاء الأخرى؟

- **ليس مجموعة prompts.** كل ملف متشابك مع غيره: الوكلاء يستشهدون بخط الأنابيب، وخط الأنابيب يستشهد ببروتوكول الأحكام، والـ CI يفرض المفردات نفسها. إنها منهجية متكاملة، لا مقتطفات متناثرة.
- **ليس إطار عمل مستقلًا ذاتيًا.** هذا نظام يُبقي الإنسان في الحلقة عن عمد — بوابتا موافقة، وانضباط git، وإيصالات في كل مرحلة. الهدف تغييرات جديرة بالثقة على قاعدة كود تهمّك، لا أقصى قدر من الاستقلالية.
- **مُكتسَب بالتجربة، لا مُخترَع.** كل قاعدة هنا تعود إلى شيء انكسر فعلًا في الإنتاج. جاءت [مكتبة أنماط الأخطاء](playbook/04-bug-patterns.md) (EN) من نحو 30 عائق مراجعة (blockers) حقيقيًا؛ وتوثّق [الملاحظات الميدانية](playbook/08-field-notes.md) (EN) إخفاقاتنا، بما فيها تلك التي يصلحها الإصدار v1.1 من هذا الخط.

## القصة

> *من ذلك النوع من الأنظمة الذي يوظَّف له فريق كامل في العادة. لم يكن هناك فريق. كان هناك Claude Code.*

مطوّر واحد، ومنصة تحصيل كبيرة «عربية أولًا»، واكتشافٌ مفاده أن جلسة ذكاء اصطناعي واحدة تكتب الكود دون إشراف تُنتج بالضبط الأخطاء التي تتوقعها من مطوّر بلا ذاكرة، وبلا مُراجع، وبلا خوف. تكثّف خط الأنابيب هذا من إصلاح ذلك — إصدارًا بعد إصدار، على مدى أكثر من 200 إصدار. اقرأ الرواية الصادقة، بما فيها ما لا يزال لا يعمل حتى الآن: [دراسة الحالة](docs/ar/case-study.ar.md).

This methodology is fully documented in English too — [start here](README.md).

## الأسئلة الشائعة

<details>
<summary><b>هل يعمل هذا مع Claude Code فقط؟</b></summary>

**صيغة ملفات الوكلاء** خاصة بـ Claude Code، فالقوالب تُثبَّت كما هي هناك فقط. أما **المنهجية** — مالك واحد لـ git، وفصل القاضي عن المُصلِح، وعقود الأحكام، والذاكرة، ومكتبة الأنماط — فتنتقل إلى أي بيئة تدعم الـ Sub-agents أو جلسات متعددة منسّقة.

</details>

<details>
<summary><b>هل يعمل مع حزم تقنية غير Laravel؟</b></summary>

نعم — هذا هو التصميم. الملفات الأساسية مستقلة عن إطار العمل ولها [جدول placeholders مسجَّل](docs/placeholders.md) (EN)؛ وLaravel + React مجرد المثال التطبيقي. المواءمة مع Django أو Rails أو Go عملية بحث-واستبدال مع صياغة خاصة بالحزمة في وكيلين.

</details>

<details>
<summary><b>كم تكلّف دورة خط الأنابيب؟</b></summary>

أكثر من جلسة واحدة، وأقل من الخطأ الذي تمنعه — نحو 3 إلى 5 أضعاف الـ tokens التي يستهلكها تكليف جلسة واحدة بالمهمة. ومسار الـ hotfix وتدرّج النماذج والمراجِعون الشرطيون هي الروافع الثلاث التي تضبطها.

</details>

<details>
<summary><b>لماذا لا يستطيع team-lead كتابة الملفات؟ أليس ذلك أسرع؟</b></summary>

إلى أن يكفّ عن كونه أسرع. المنسّق الذي يستطيع «إصلاح شيء على عجل» يتوقف عن التفويض، ويراكم سياقًا من أداء عمل الجميع، وينحدر إلى الجلسة الواحدة المثقلة التي وُجد هذا التصميم كله للفرار منها. قيد الأدوات هو الانضباط نفسه.

</details>

إجابات أخرى — الفِرَق المصغّرة، الاختبارات المستهدفة، ولماذا لا يوجد وكيل نشر: [docs/faq.md](docs/faq.md) (EN).

## المساهمة

المساهمات مرحّب بها — خصوصًا مواءمات `examples/<your-stack>/` وأنماط أخطاء مدعومة بالأدلة: [CONTRIBUTING.md](CONTRIBUTING.md) (EN). ولتقارير الأمان وتسريب البيانات: [SECURITY.md](SECURITY.md) (EN).

</div>

---

<div align="center" dir="rtl">

[دليل البدء](docs/ar/getting-started.ar.md) &nbsp;·&nbsp;
[نظرة عامة على المنهجية](docs/ar/playbook-overview.ar.md) &nbsp;·&nbsp;
[دراسة الحالة](docs/ar/case-study.ar.md) &nbsp;·&nbsp;
[الوكلاء](agents/) &nbsp;·&nbsp;
[القوالب](templates/) &nbsp;·&nbsp;
[الأمثلة](examples/)

[MIT](LICENSE) © 2026 [Ali Kwan](https://alikwan.com) &nbsp;·&nbsp; إن أنقذك هذا الدليل من دمجٍ سيّئ، فنجمة ⭐ تساعد غيرك على العثور عليه.

[⬆ العودة إلى الأعلى](#readme-top)

</div>
