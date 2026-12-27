<div dir="rtl">

# دستور کار: بازیابی و اتمام گام ۴ روی مخزن jobvision

## چرا این پرامپت نوشته شد (یک پاراگراف)

در اجرای قبلی، متن همه‌ی سلول‌ها با مرجع گام ۴ برابر شد (`0 cell(s) change`) ولی فایل بایت‌به‌بایت
عین مرجع نشد (`byte for byte: NO`) و دیف نوت‌بوک هم از ۴+/۴− به ۸+/۸− رسید. یعنی سورس سلول‌ها
درست است، ولی خودِ فایل بعد از اعمال جایی ذخیره/دستکاری شده و خروجی‌ها یا شیوه‌ی ذخیره‌اش عوض شده
(محتمل‌ترین علت: باز شدن و ذخیره شدن نوت‌بوک در Jupyter یا VS Code). راه درست، تعمیر دستی نیست:
هر دو فایل به حالت کامیت‌شده (HEAD) برمی‌گردند و گام ۴ از اول و تمیز اعمال می‌شود — این کار چیزی را
از دست نمی‌دهد، چون همه‌ی تغییرات گام ۴ در پوشه‌ی `commit_04` آماده است و اعمال دوباره دقیقاً
همان فایل مرجع را می‌سازد (دفعه‌ی اول هم دقیقاً همین‌طور شد: چک اول `byte for byte: yes` بود).

در این کار هیچ متنی را خودت ننویس، هیچ سلولی را دستی ویرایش نکن، و نوت‌بوک را در Jupyter یا
VS Code باز و ذخیره نکن. اگر در هر مرحله خروجی با آنچه این‌جا نوشته شده فرق داشت، همان‌جا بایست و گزارش کن.

مسیرها:

- مخزن: `C:\Users\Saeid\Desktop\Data-Scientist-d-learn\jobvision-labor-market-v2`
- پوشه‌ی دستور کار (بیرون از مخزن): `C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff`

## ۱. برگرداندن هر دو فایل به HEAD و تأیید تمیزی

اول، برای گزارش، اندازه و هش فایل فعلی را یادداشت کن:

```
cd "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\jobvision-labor-market-v2"
git status --short
git log -1 --format=%h
Get-FileHash jobvision_analysis.ipynb -Algorithm MD5
```

(انتظار: آخرین کامیت `7b65e12` و فقط دو فایل `M`؛ هش فعلی را در گزارش بنویس، با مرجع برابر نخواهد بود.)

بعد فقط همین دو فایل را به نسخه‌ی کامیت‌شده برگردان:

```
git checkout -- jobvision_analysis.ipynb reports/jobvision_report.pdf
git status --short
```

`git status --short` باید کاملاً خالی باشد. اگر فایل دیگری هم تغییر کرده بود، دست به آن نزن و گزارش کن.

## ۲. بررسی گام ۴ از حالت تمیز

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04" --check
```

باید دقیقاً این خروجی بیاید:

```
replaced  cell 38  f9e8746e  code      # ---------- ۲.۲.۳ تحلیل جغرافیایی و تمرکز استانی بازار کار ----------

replaced  cell 40  a224intro  markdown  ## ۲.۲.۴. محبوب‌ترین بخش‌های شغلی، عناوین و تخصص‌ها در هر صنعت

replaced  cell 42  a224ans1  markdown  **پاسخ بخش ۲.۲.۴:**

3 cell(s) change; 64 cells after the step (before: 64).
result equals the reference notebook byte for byte: yes
```

اگر این بار هم `NO` آمد: بایست، کامیت نکن، و همراه گزارش این دو دستور را هم اجرا کن و بفرست:

```
Get-FileHash "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04\jobvision_analysis.ipynb" -Algorithm MD5
(Get-Item "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04\jobvision_analysis.ipynb").Length
```

(مرجع درست: اندازه‌ی ۸۱۱۱۲۰۱ و هش `818B00114D2D5A5799E206A3BE5F3E98`؛ اگر فایل مرجع روی ویندوز فرق دارد، یعنی هنگام کپی‌کردن دست خورده است.)

## ۳. اعمال

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04"
git status --short
git diff --numstat -- jobvision_analysis.ipynb
git diff --stat
```

انتظار:

- فقط `M jobvision_analysis.ipynb` و `M reports/jobvision_report.pdf`
- `git diff --numstat -- jobvision_analysis.ipynb` برابر `4  4  jobvision_analysis.ipynb` (نه ۸/۸)

از اینجا تا پایان کار نوت‌بوک را در هیچ ویرایشگری باز و ذخیره نکن.

## ۴. راستی‌آزمایی با اجرای کامل (روی یک کپی، نه روی فایل مخزن)

در PowerShell:

```
python -m jupyter nbconvert --to notebook --execute jobvision_analysis.ipynb --output check_run.ipynb --output-dir "$env:TEMP\jv_check" --ExecutePreprocessor.timeout=3600
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04" --verify "$env:TEMP\jv_check\check_run.ipynb"
```

(در cmd به‌جای `$env:TEMP` بنویس `%TEMP%`.) اجرای کل نوت‌بوک چند دقیقه طول می‌کشد.

خط آخر `--verify` باید این باشد: `RESULT: all compared tables are the same`. اگر سلولی `DIFFERENT` بود، کامیت نکن و همان خروجی را گزارش کن.

اجرا شکل‌های `outputs/figures` را دوباره ذخیره می‌کند؛ بعد از اجرا برگردانشان:

```
git checkout -- outputs/figures
git status --short
```

باید فقط همان دو خط مرحله‌ی ۳ بمانند.

## ۵. کامیت گام ۴

```
git add jobvision_analysis.ipynb reports/jobvision_report.pdf
git commit -F "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_04\commit_message.txt"
git show --stat HEAD
```

در `git show --stat HEAD` برای نوت‌بوک باید `4 insertions(+), 4 deletions(-)` دیده شود. متن کامیت را تغییر نده.
`git push` فقط وقتی که خواسته شد.

## ۶. گزارش پایان کار

خروجی مرحله‌های ۱ (هش قبل از برگرداندن)، ۲، ۴ (`--verify`) و `git show --stat HEAD` را بده.

</div>
