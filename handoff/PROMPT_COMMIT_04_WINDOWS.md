<div dir="rtl">

# دستور کار: اعمال گام ۴ روی مخزن jobvision (نسخه‌ی اصلاح‌شده)

این فایل نسخه‌ی اصلاح‌شده‌ی `PROMPT_WINDOWS.md` است و همان را جایگزین می‌کند: در نسخه‌ی قبلی انتظار دیف
`19 insertions(+), 17 deletions(-)` نوشته شده بود، ولی دیف واقعی این گام با گیت استاندارد
`4 insertions(+), 4 deletions(-)` است (با شبیه‌سازی محلی در ۲۷ دسامبر ۲۰۲۶ تأیید شد). بقیه‌ی دستورها عین نسخه‌ی قبلی است.

در این کار هیچ متنی را خودت ننویس و هیچ سلولی را دستی ویرایش نکن. همه‌ی تغییرات آماده است و فقط با اسکریپت `apply_commit.py` اعمال می‌شود. اگر در هر مرحله خروجی با آنچه این‌جا نوشته شده فرق داشت، همان‌جا بایست و خروجی را گزارش کن؛ چیزی را خودت درست نکن.

مسیرها:

- مخزن: `C:\Users\Saeid\Desktop\Data-Scientist-d-learn\jobvision-labor-market-v2`
- پوشه‌ی دستور کار (بیرون از مخزن): `C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff`

همه‌ی دستورها از ریشه‌ی مخزن اجرا می‌شوند و `apply_commit.py` فایل `jobvision_analysis.ipynb` را در همین پوشه‌ی جاری می‌جوی؛ از پوشه‌ی دیگری اجرا نکن.

## ۱. وضعیت مخزن

```
cd "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\jobvision-labor-market-v2"
git status --short
git log -1 --format=%h
```

`git status` باید خالی باشد و آخرین کامیت، کامیت گام ۳ (یا هش همان کامیت) باشد. اگر نیست، بایست و گزارش کن.

## ۲. بررسی بدون نوشتن

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04" --check
```

باید این دو خط هم در خروجی باشد:

```
3 cell(s) change; 64 cells after the step (before: 64).
result equals the reference notebook byte for byte: yes
```

اگر تعداد سلول‌ها بیشتر از ۳ بود، یعنی گام‌های پیشین هنوز کامیت نشده‌اند؛ در آن حالت هم خروجی درست است ولی اول همان گام‌ها را کامیت کن و بعد این گام را دوباره `--check` بگیر. اگر پاسخ `NO` بود یا خط `STOP` آمد: بایست و گزارش کن.

## ۳. اعمال

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04"
git status --short
git diff --stat
```

انتظار: `M jobvision_analysis.ipynb` و `M reports/jobvision_report.pdf`؛ و برای نوت‌بوک
`1 file changed, 4 insertions(+), 4 deletions(-)` (نه 19/17 نسخه‌ی قبلی).

نوت‌بوک را در این مرحله در Jupyter یا VS Code باز و ذخیره نکن.

## ۴. راستی‌آزمایی با اجرای کامل (روی یک کپی، نه روی فایل مخزن)

PowerShell:

```
python -m jupyter nbconvert --to notebook --execute jobvision_analysis.ipynb --output check_run.ipynb --output-dir "$env:TEMP\jv_check" --ExecutePreprocessor.timeout=3600
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04" --verify "$env:TEMP\jv_check\check_run.ipynb"
```

(در cmd به‌جای `$env:TEMP` بنویس `%TEMP%`.) اجرای کل نوت‌بوک چند دقیقه طول می‌کشد.

خط آخر باید این باشد: `RESULT: all compared tables are the same`. اگر سلولی `DIFFERENT` بود، کامیت نکن و همان خروجی را گزارش کن.

بخش ۲.۲.۳ سه خروجی جدول و بخش ۲.۲.۴ پنج خروجی جدول دارد، پس اگر یکی از آن‌ها `DIFFERENT` شد یعنی اجرا با داده‌ی همین مخزن عدد دیگری می‌دهد؛ در آن صورت هم کامیت نکن.

اجرا شکل‌های `outputs/figures` را دوباره ذخیره می‌کند. در این گام متن یادداشت نمودار ۲.۲.۷ عوض شده، ولی
تصویر ذخیره‌شده‌ی نوت‌بوک دست‌نخورده می‌ماند؛ پس بعد از اجرا:

```
git checkout -- outputs/figures
git status --short
```

اگر خواستی تصویر نمودار ۲.۲.۷ با یادداشت تازه هم به‌روز شود، همان کپی اجراشده را باز کن یا فقط سلول ۲.۲.۳ را
یک بار در نوت‌بوک اجرا کن و تصویر تازه را جداگانه کامیت کن؛ در این گام لازم نیست.

## ۵. کامیت

```
git add jobvision_analysis.ipynb reports/jobvision_report.pdf
git commit -F "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04\commit_message.txt"
git show --stat HEAD
```

متن کامیت را تغییر نده. `git push` فقط وقتی که خواسته شد.

## ۶. گزارش پایان کار

خروجی مرحله‌های ۲ و ۴ و `git show --stat HEAD` را بده.

</div>
