# نصب اسکیل data-storytelling در هرمس روی ویندوز

**هشدار دربارهٔ URL:** آدرس `https://raw.githubusercontent.com/wshobson/agents/main/SKILL.md` درست نیست (۴۰۴ می‌دهد). فایل واقعی در مسیر `plugins/business-analytics/skills/data-storytelling/SKILL.md` ریپوی `wshobson/agents` است و یک فایل کمکی هم دارد (`references/details.md`) که خودِ SKILL.md به آن ارجاع می‌دهد. هر دو را دانلود کن.

**نکتهٔ ویندوز:** در PowerShell دستور `curl` یک alias قدیمی است و `-sL -o` را نمی‌فهمد؛ یا از `Invoke-WebRequest` استفاده کن (نسخهٔ PowerShell پایین) یا صریحاً `curl.exe` بنویس (نسخهٔ CMD پایین). در PowerShell به‌جای `&&` از `;` استفاده شده (سازگار با همهٔ نسخه‌ها).

## گزینهٔ ۱ — PowerShell (پیشنهادی؛ یک بلوک را یکجا بچسبان)

```powershell
New-Item -ItemType Directory -Force -Path "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\references" | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md" -OutFile "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\SKILL.md"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/references/details.md" -OutFile "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\references\details.md"
```

## گزینهٔ ۲ — CMD (معادل دقیق دستور لینوکسی تو)

```bat
mkdir "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\references"
curl.exe -sL https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md -o "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\SKILL.md"
curl.exe -sL https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/references/details.md -o "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\references\details.md"
```

(در CMD لازم نیست `-p` باشد؛ `mkdir` ویندوز خودش پوشه‌های میانی را می‌سازد و اگر پوشه از قبل باشد فقط پیام می‌دهد — خطا نیست.)

## وارسی بعد از نصب

```powershell
Get-Content "C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills\data-storytelling\SKILL.md" -TotalCount 5
hermes skills list
hermes skills audit
```

باید `name: data-storytelling` ببینی، اسکیل در لیست هرمس بیاید و audit رد شود؛ بعد در هرمس یک جلسهٔ تازه باز کن (`/reset`) تا اسکیل لود شود. تست سریع: از هرمس بخواه برای یک یافتهٔ عددی یک روایت ارائه‌ای بسازد — باید با الگوی «so what اول، سه نکته، پایان با اقدام» جواب بدهد.

منبع مسیر فایل: https://github.com/wshobson/agents/tree/main/plugins/business-analytics/skills/data-storytelling
