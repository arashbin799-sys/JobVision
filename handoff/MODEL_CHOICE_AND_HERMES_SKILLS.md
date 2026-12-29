# انتخاب مدل با بودجهٔ کم + اسکیل‌های هرمس برای تحلیل داده

**بودجهٔ تو:** ~۱ دلار روی مدل‌های OpenAI تا GPT-6.2-Astra، ~۰٫۷ دلار روی مدل‌های Anthropic، ~۰٫۷ دلار روی مدل‌های Gemini (آخرین نسل‌ها).
**ورودی واقعیِ کار:** فقط متن مارک‌داون نوت‌بوک = **۱۰۱٬۷۹۱ کاراکتر / ۱۷٬۸۱۷ کلمه ≈ ۴۰ تا ۵۵ هزار توکن** (کل JSON نوت‌بوک ۸٫۱۴ مگابایت است و اصلاً نباید فرستاده شود). خروجی پرامپتِ قبلی سقف ۲۵۰۰ کلمه ≈ ۴ تا ۶ هزار توکنِ قابل‌مشاهده دارد؛ توکن‌های thinking/reasoning هم مثل خروجی حساب می‌شوند و همین‌جا خطر بودجه است.

## ۱) حساب هزینهٔ یک اجرای کامل (ورودی ~۵۵ هزار توکن فرض شده)

| مدل | قیمت $/1M (ورودی/خروجی) | هزینهٔ ورودی | هزینهٔ خروجی+thinking (سناریو) | جمع یک اجرا | در اعتبار تو |
|---|---|---|---|---|---|
| **GPT-6.2 Astra** (Standard) | ۸ / ۴۰ | ۰٫۴۴$ | قابل‌مشاهده ۵k = ۰٫۲۰$ + reasoning ‏۱۰k = ۰٫۴۰$ | **~۱٫۰۴$** | ❌ یک اجرا کل ۱$ را می‌خورد؛ reasoning در Astra قابل خاموش‌کردن نیست |
| GPT-6.2 Astra (Batch) | ۴ / ۲۰ | ۰٫۲۲$ | ۰٫۱۰$ + ۰٫۲۰$ | ~۰٫۵۲$ | ✅ فقط به‌صورت Batch و یک‌بار |
| **Gemini 4 Neon** | ۳ / ۱۵ | ۰٫۱۷$ | medium: مجموع ~۱۸k توکن = ۰٫۲۷$ | **~۰٫۴۴$** | ✅ یک اجرا + کمی جا برای اصلاح؛ high پیش‌فرض ممکن است تا ~۰٫۶$ برود |
| Gemini 4 Neon (Batch) | ۱٫۵ / ۷٫۵ | ۰٫۰۸$ | ۰٫۱۴$ | ~۰٫۲۲$ | ✅✅ دو اجرا |
| **Claude Sonnet 5/5.5** | ۲ / ۱۰ | ~۰٫۱۴$ (با اثر توکنایزر +۳۰٪: ~۷۰k توکن مؤثر) | خروجی+thinking ‏~۱۳k = ۰٫۱۳$ | **~۰٫۲۷$** | ✅✅ دو اجرا در ۰٫۷$ |

## ۲) پیشنهاد نهایی

### انتخاب اول: Claude Sonnet 5.5 (از اعتبار Anthropic)
- ارزان‌ترین اجرای مطمئنِ قوی: ~۰٫۲۷$ برای هر اجرا، یعنی با ۰٫۷$ یک اجرای اصلی + یک اجرای اصلاح/ادامه داری.
- برای این کار (فارسیِ استدلال مدیریتی، پیروی دقیق از قالب ۴ بخشی، «کد اجرا نکن» را جدی‌گرفتن) خروجی‌اش از Gemini برای ارائهٔ شفاهی روان‌تر است.
- تنظیمات امن برای بودجه: Thinking را روی حالت متوسط/محدود بگذار (نه حداکثر)، سقف خروجی (max tokens) را روی **۸۱۹۲** ببند تا یک جوابِ بی‌انتها نتواند کل اعتبار را بسوزاند.

### انتخاب دوم (اگر استدلال عددی‌اش را بیشتر پسندیدی): Gemini 4 Neon با thinking = medium
- Neon در استدلال کمی/علمی قوی معرفی شده و قیمتش تخت روی کل پنجرهٔ ۱M است؛ اما thinking جزو خروجی حساب می‌شود و **پیش‌فرضش high است** — حتماً روی **medium** بگذار، وگرنه یک اجرا می‌تواند ~۰٫۶$ بسوزاند. سقف خروجی را **۱۶۳۸۴** بگذار (در Neon سقف شامل thinking هم می‌شود؛ خیلی پایین ببندی جواب نصف‌کاره می‌شود و مجبور به اجرای دوم می‌شوی).
- چون قبلاً جواب Neon را گرفته‌ای و راضی بوده‌ای، اگر خروجی‌اش فارسیِ روانی داشت، همین را با medium ادامه بده؛ لازم نیست عوضش کنی.

### Astra را برای این کار نگیر (مگر Batch)
- قوی‌ترین است، ولی $8/$40 و reasoning اجباری یعنی یک اجرای معمولی ~۱$ می‌شود و اگر خروجی طولانی شود از سقف رد می‌شوی و وسط کار قطع می‌شود.
- اگر اصرار داری، فقط از مسیر **Batch** ($4/$20، ناهمگام) و با سقف خروجی بسته استفاده کن؛ سودش نسبت به Sonnet برای «خواندن متن موجود» متناسب با قیمتش نیست.

### قانون خرج‌کردن بودجه
1. فقط **یک اجرای اصلی** با پرامپت قبلی (`STRONG_MODEL_PROMPT.md`) روی مدل انتخابی.
2. اجرای دوم فقط اگر خروجی بریده شد یا بخش ۴ (چکیده اسلاید) ناتمام ماند — و آن‌وقت فقط ادامهٔ همان بخش را بخواه («فقط اسلایدهای ۲.۳.۲ به بعد را ادامه بده»)، نه اجرای از اول.
3. اعمال اصلاح‌ها و ساخت اسلاید با مدل ارزان (Haiku/Flash/mini) — پول مدل قوی را خرج ویرایش نکن.

## ۳) اسکیل‌های هرمس (Hermes) برای تحلیل داده

هرمس اسکیل را به‌صورت فایل `SKILL.md` لود می‌کند و فقط موقع نیاز می‌خواند (لیست فشردهٔ اسکیل‌ها اول جلسه ~۳k توکن بار می‌شود) — یعنی اسکیلِ درست هم هزینهٔ توکنت را کم می‌کند، هم مدل را منضبط.

### الف) اسکیل رسمی آمادهٔ نصب — Jupyter
در کاتالوگ رسمی هرمس دو مورد دیتاساینسی هست:
- **Bundled (از پیش همراه هرمس):** `data-science/jupyter-live-kernel` — اجرای تعاملی پایتون روی کرنل زندهٔ Jupyter برای وقتی که کار اکتشافی/ساخت‌وساز گام‌به‌گام است. اول چک کن داری: `hermes skills list`
- **Official Optional (با نصب صریح):** `official/data-science/jupyter-notebook` — همان کار با کرنل زنده (hamelnb):
  ```
  hermes skills install official/data-science/jupyter-notebook
  ```
  نکتهٔ مهمش برای بودجه: همیشه با فلگ `--compact` اجرا کن؛ خروجی JSON خام خیلی پرحرف است و توکن می‌سوزاند.

کاربردش برای تو: **اجرا و وارسی عددیِ ارزان** (با مدل ارزان داخل هرمس)، نه جایگزین مدل قوی. مدل قوی فقط قضاوت می‌کند؛ هرمس+این اسکیل کارهای ماشینی را ارزان انجام می‌دهد.

### ب) اسکیل سفارشی پیشنهادی من — notebook-supervisor (متن آمادهٔ نصب)

این اسکیل دقیقاً کارِ همین پروژه را می‌کند و هیچ اسکیل آماده‌ای جایش را نمی‌گیرد: استخراج ارزانِ مارک‌داون، داوری، اصلاحات اصلی، استدلال مدیریتی، چکیدهٔ اسلاید. نصب: پوشهٔ `~/.hermes/skills/data-science/notebook-supervisor/` بساز، دو فایل زیر را بگذار، بعد `hermes skills list` بگیر تا ثبت شود. (توضیح اسکیل را یک جمله و دقیق بنویس؛ همان یک خط است که تعیین می‌کند هرمس چه وقت لودش کند.)

**`SKILL.md`:**
```markdown
---
name: notebook-supervisor
description: Audits a Jupyter notebook's markdown conclusions, flags only major fixes, extracts managerial implications, and drafts a slide-by-slide markdown abstract; use when asked to review, judge, summarize, or prepare presentation text for a notebook/report. Do not use for running or modifying analysis code.
version: 1.0.0
---

## When to Use
- Asked to judge whether notebook answers match a project brief, review conclusions, or prepare defense/presentation text.
- Not for executing analysis, recomputing numbers, or editing cells (use jupyter-live-kernel / jupyter-notebook skill for execution).

## Procedure
1. Extract markdown cheaply, never load raw notebook JSON:
   `python3 scripts/extract_markdown.py <notebook.ipynb> > /tmp/nb_markdown.txt`
2. Read project-brief.md first; judge each subsection against its brief question (correct / incomplete / wrong).
3. Flag only major fixes: conclusion contradicts its own cell numbers; unsupported causal claim; unanswered brief question; backbone method outside the taught course syllabus. For each: cell id + exact quote + one-line reason + replacement sentence.
4. Write managerial implications per main section as: Finding -> so what -> action. Use only numbers already in the notebook; keep correlation vs causation distinct; carry the salary-disclosure caveat where relevant.
5. Draft a slide-by-slide markdown abstract (max 3 bullets/slide, max 2 numbers/slide, 'if asked' answer only for sensitive slides). Do not build slides.
6. Cap total output at 2500 words; never ask clarifying questions; state assumptions in at most 3 lines.

## Pitfalls
- Never load the raw .ipynb JSON (base64 images burn context budget).
- Never recompute numbers or verify every value — that is the cheap model's job.
- Style preferences (آستانه‌ها، واژه‌ها) are not errors unless they change a conclusion.
- Output must be simple, fluent Persian; English terms only in parentheses.

## Verification
- Check every quoted sentence exists verbatim in the extracted markdown (grep).
- Confirm no new numbers were introduced; every number traces to a notebook cell/table.
```

**`scripts/extract_markdown.py`:**
```python
import json, sys
nb = json.load(open(sys.argv[1], encoding='utf-8'))
for i, c in enumerate(nb['cells']):
    if c['cell_type'] == 'markdown':
        print(f"\n### cell{i} id={c.get('id')}\n" + ''.join(c['source']))
```

### ج) دو چکِ سریع در هرمس
- برای خواندن PDF گزارش با مدل ارزان: اگر اسکیل `productivity/pdf` در لیستت هست فعالش کن (`hermes skills list | grep -i pdf`)؛ اگر نیست، لازم نیست نصبش کنی — متن PDF را با اسکریپت استخراج کن.
- بعد از نصب هر اسکیل: `hermes skills audit` بگیر (اسکن امنیتی هرمس؛ اسکیل‌های ناشناس را کامل بخوان و با `--force` از گیت رد نشو).

## ۴) گردش‌کار بهینه با بودجهٔ تو (خلاصه)

1. **مدل قوی (یک اجرا):** Sonnet 5.5 (یا Neon با thinking=medium اگر خروجی قبلی‌اش را پسندیدی) + پرامپت `STRONG_MODEL_PROMPT.md` + اسکیل `notebook-supervisor`. ورودی: dump مارک‌داون (~۵۰k توکن).
2. **هرمس + اسکیل Jupyter (ارزان):** اعمال اصلاح‌های بخش ۲، وارسی عددی در صورت نیاز، ساخت اسلاید از چکیدهٔ مارک‌داون — با مدل ارزان و فلگ `--compact`.
3. اجرای دومِ مدل قوی فقط برای ادامهٔ بخش ناتمام. تمام.

**منابع قیمت:** صفحهٔ رسمی قیمت OpenAI (Astra ‏$8/$40، کش $0.40)؛ صفحهٔ مدل GPT-6.2-Astra در OpenAI؛ معرفی Gemini 4 Neon در وبلاگ گوگل ($3/$15، thinking جزو خروجی)؛ مقایسه‌های قیمت دسامبر ۲۰۲۶ (Sonnet ‏$2/$10، Batch نصف قیمت). کاتالوگ اسکیل‌های هرمس: صفحهٔ Bundled Skills و Optional Skills در مستندات Hermes Agent.
