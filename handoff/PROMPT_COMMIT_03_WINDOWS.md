<div dir="rtl">

# دستور کار: اعمال گام ۳ روی مخزن jobvision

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
git log -1 --format=%s
```

`git status` باید خالی باشد و آخرین کامیت، کامیت گام ۲ باشد (موضوعش با «بازبینی بخش ۲.۱.۵ تا ۲.۱.۸» شروع می‌شود). اگر نیست، بایست و گزارش کن.

شرح گام (فایل `commit_03\COMMIT.md`): بخش‌های ۲.۲.۱ و ۲.۲.۲ — در سلول ۳۵ آزمون t ولچ به آزمون t معمولی برمی‌گردد و p-value خیلی کوچک به‌صورت `< 1e-300` نمایش داده می‌شود؛ در سلول ۳۶ مقدار `t = 18.0` جای `18.1` می‌نشیند و «ولچ» حذف می‌شود.

## ۲. بررسی بدون نوشتن

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_03" --check
```

باید دقیقاً این خروجی بیاید (خط‌های سلول ممکن است در ترمینال شکسته شوند، متن‌شان همین است):

```
replaced  cell 35  e73b2ef3  code      # ---------- ۲.۲.۲ پویایی دستمزدها و تورم بخشی ----------
replaced  cell 36  2e757b5c  markdown  **پاسخ بخش ۲.۲.۲:**
2 cell(s) change; 64 cells after the step (before: 64).
result equals the reference notebook byte for byte: yes
```

اگر تعداد سلول‌ها ۷ شد، یعنی گام ۲ هنوز کامیت نشده است؛ در آن حالت هم خروجی درست است ولی اول همان گام‌ها را کامیت کن و بعد این گام را دوباره `--check` بگیر. اگر پاسخ `NO` بود یا خط `STOP` آمد: بایست و گزارش کن.

## ۳. اعمال

```
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_03"
git status --short
git diff --stat
```

انتظار: `M jobvision_analysis.ipynb` و `M reports/jobvision_report.pdf`؛ و برای نوت‌بوک `1 file changed, 5 insertions(+), 5 deletions(-)`.

نوت‌بوک را در این مرحله در Jupyter یا VS Code باز و ذخیره نکن؛ ذخیره‌کردن خروجی همه‌ی سلول‌ها را عوض می‌کند و کامیت شلوغ می‌شود.

## ۴. راستی‌آزمایی با اجرا (روی یک کپی، نه روی فایل مخزن)

در PowerShell:

```
python -m jupyter nbconvert --to notebook --execute jobvision_analysis.ipynb --output check_run.ipynb --output-dir "$env:TEMP\jv_check" --ExecutePreprocessor.timeout=3600
python "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\apply_commit.py" "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_03" --verify "$env:TEMP\jv_check\check_run.ipynb"
```

(در cmd به‌جای `$env:TEMP` بنویس `%TEMP%`.) اجرای کل نوت‌بوک چند دقیقه طول می‌کشد.

خط آخر باید این باشد: `RESULT: all compared tables are the same`. اگر سلولی `DIFFERENT` بود، کامیت نکن و همان خروجی را گزارش کن.

در جدول ۲.۲.۷ سلول ۳۵ باید این مقادیر دیده شوند: آزمون t اسمی `t = 129.0` با `p < 1e-300` و آزمون t حقیقی `t = 18.0` با `p = 3.91e-72` (قبل از این گام: ولچ، `139.4` با `p = 0.00e+00` و `18.1` با `7.98e-73`). این گام هیچ شکلی را عوض نکرده است، ولی اجرا شکل‌های `outputs/figures` را دوباره ذخیره می‌کند؛ پس بعد از اجرا:

```
git checkout -- outputs/figures
git status --short
```

باید فقط همان دو خط مرحله‌ی ۳ بمانند.

## ۵. کامیت

```
git add jobvision_analysis.ipynb reports/jobvision_report.pdf
git commit -F "C:\Users\Saeid\Desktop\Data-Scientist-d-learn\handoff\commit_03\commit_message.txt"
git show --stat HEAD
```

متن کامیت را تغییر نده. `git push` فقط وقتی که خواسته شد.

## ۶. گزارش پایان کار

خروجی مرحله‌های ۲ و ۴ و `git show --stat HEAD` را بده.

</div>
