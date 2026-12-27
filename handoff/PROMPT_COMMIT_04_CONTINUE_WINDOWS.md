<div dir="rtl">

# دستور کار: ادامه‌ی گام ۴ روی مخزن jobvision (از جایی که ایستادیم)

وضعیت فعلی را از گزارش قبلی خودت می‌دانیم: آخرین کامیت `7b65e12` (گام ۳) است، تغییرات گام ۴
با `apply_commit.py` روی فایل‌ها اعمال شده‌اند ولی چون دیف نوت‌بوک `4 insertions(+), 4 deletions(-)`
شد و پرامپت قبلی `19/17` انتظار داشت، در مرحله‌ی ۳ ایستادی و اجرای راستی‌آزمایی و کامیت انجام نشد.
عدد ۴/۴ **درست** است (نسخه‌ی اصلاح‌شده‌ی پرامپت در `PROMPT_COMMIT_04_WINDOWS.md` همین را می‌گوید).

در این ادامه: **هیچ متنی را خودت ننویس، هیچ سلولی را دستی ویرایش نکن، و فایل‌ها را ریست یا دوباره اعمال نکن.**
فقط وضعیت فعلی را تأیید کن، راستی‌آزمایی با اجرا را انجام بده و اگر قبول شد کامیت کن.

مسیرها:

- مخزن: `C:\Users\Saeid\Desktop\Data-Scientist-d-learn\jobvision-labor-market-v2`
- پوشه‌ی دستور کار (بیرون از مخزن): `C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff`

## ۱. تأیید وضعیت فعلی (قبل از هر کار دیگری)

```
cd "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\jobvision-labor-market-v2"
git status --short
git log -1 --format=%h
git diff --stat
```

انتظار:

- آخرین کامیت `7b65e12` باشد (کامیت گام ۳).
- `git status --short` دقیقاً همین دو خط را نشان دهد و هیچ چیز دیگری نباشد:

```
 M jobvision_analysis.ipynb
 M reports/jobvision_report.pdf
```

- دیف نوت‌بوک `4 insertions(+), 4 deletions(-)` باشد (دیف بزرگ PDF طبیعی است؛ باینری است).

اگر وضعیت چیز دیگری بود (مثلاً فایل‌ها ریست شده‌اند یا فایل سومی تغییر کرده)، همان‌جا بایست و خروجی را گزارش کن؛ خودت دست به فایل‌ها نزن.

بعد تأیید کن گام ۴ از قبل اعمال شده است (این دستور چیزی نمی‌نویسد):

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04" --check
```

انتظار این بار:

```
0 cell(s) change; 64 cells after the step (before: 64).
result equals the reference notebook byte for byte: yes
```

اگر به‌جای ۰ سلول، ۳ سلولِ گام ۴ را نشان داد، یعنی فایل‌ها به حالت HEAD برگشته‌اند؛ در آن صورت
اسکریپت را بدون `--check` یک بار اجرا کن تا اعمال شود، و بعد دوباره همین `--check` را بگیر تا ۰ سلول ببینی.
اگر پاسخ `NO` بود یا خط `STOP` آمد: بایست و گزارش کن.

## ۲. راستی‌آزمایی با اجرای کامل (روی یک کپی، نه روی فایل مخزن)

در PowerShell:

```
python -m jupyter nbconvert --to notebook --execute jobvision_analysis.ipynb --output check_run.ipynb --output-dir "$env:TEMP\jv_check" --ExecutePreprocessor.timeout=3600
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04" --verify "$env:TEMP\jv_check\check_run.ipynb"
```

(در cmd به‌جای `$env:TEMP` بنویس `%TEMP%`.) اجرای کل نوت‌بوک چند دقیقه طول می‌کشد.

خط آخر `--verify` باید این باشد: `RESULT: all compared tables are the same`. اگر سلولی `DIFFERENT` بود، کامیت نکن و همان خروجی را گزارش کن.

بخش ۲.۲.۳ سه خروجی جدول و بخش ۲.۲.۴ پنج خروجی جدول دارد، پس اگر یکی از آن‌ها `DIFFERENT` شد یعنی اجرا با داده‌ی همین مخزن عدد دیگری می‌دهد؛ در آن صورت هم کامیت نکن.

اجرا شکل‌های `outputs/figures` را دوباره ذخیره می‌کند؛ در این گام متن یادداشت نمودار ۲.۲.۷ عوض شده ولی
تصویر ذخیره‌شده‌ی نوت‌بوک دست‌نخورده می‌ماند، پس بعد از اجرا برگردانشان:

```
git checkout -- outputs/figures
git status --short
```

باید فقط همان دو خط مرحله‌ی ۱ بمانند.

## ۳. کامیت گام ۴

```
git add jobvision_analysis.ipynb reports/jobvision_report.pdf
git commit -F "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04\commit_message.txt"
git show --stat HEAD
```

متن کامیت را تغییر نده. در `git show --stat` برای نوت‌بوک همان `4 insertions(+), 4 deletions(-)` را می‌بینی؛ درست است، به‌خاطرش متوقف نشو.
`git push` فقط وقتی که خواسته شد.

## ۴. گزارش پایان کار

خروجی مرحله‌های ۱ و ۲ (`--verify`) و `git show --stat HEAD` را بده.

</div>
