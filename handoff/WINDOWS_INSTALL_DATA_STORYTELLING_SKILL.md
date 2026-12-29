# نصب اسکیل data-storytelling در هرمس روی ویندوز — نسخهٔ مرحله‌ای

نسخهٔ قبلی (بلوک یکجای PowerShell/CMD) برای بعضی ویندوزها خطا می‌دهد. علت‌های معمول: قاطی‌کردن بلوک PowerShell با CMD (یا برعکس)، و PowerShell قدیمی نسخهٔ ۵٫۱ که بدون `-UseBasicParsing` و بدون TLS 1.2 به گیت‌هاب وصل نمی‌شود. از **روش ۰** شروع کن؛ اگر نشد روش ۱ (PowerShell، خط‌به‌خط)، و اگر باز نشد روش دستی بدون ترمینال. خطاها را خط‌به‌خط بزن، نه کل بلوک را یکجا.

## روش ۰ — نصب مستقیم با خودِ هرمس (ساده‌ترین؛ در هر دو ترمینال کار می‌کند)

```bat
hermes skills install https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md
```

بعد:

```bat
hermes skills list
```

اگر `data-storytelling` در لیست آمد تمام است (فایل کمکی `references/details.md` در نصب URLای نمی‌آید ولی اسکیل بدون آن هم کار می‌کند). اگر نوشتن `hermes` خطای «Recognized ... is not recognized» داد، هرمس در PATH این ترمینال نیست؛ برو روش ۱ یا دستی.

## روش ۱ — PowerShell، خط‌به‌خط (فقط داخل PowerShell آبی)

۱) اول فعال‌کردن TLS 1.2 برای PowerShell قدیمی:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

۲) رفتن به پوشه و ساخت زیرپوشه (مسیر طولانی فقط یک بار اینجا می‌آید):

```powershell
cd C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills
mkdir data-storytelling\references
cd data-storytelling
```

۳) دانلود دو فایل (حالا اسم خروجی کوتاه است):

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md" -OutFile SKILL.md
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/references/details.md" -OutFile references\details.md
```

۴) وارسی:

```powershell
dir
Get-Content SKILL.md -TotalCount 5
hermes skills list
```

باید `name: data-storytelling` ببینی. اگر `SKILL.md` فقط چند بایت بود یا داخلش `404: Not Found` بود یعنی URL جابه‌جا شده؛ همان فایل متنی را پاک کن و دوباره از قدم ۳ بزن.

معادل CMD روش ۱ (فقط داخل CMD سیاه؛ به‌جای قدم ۳ این دو خط، بقیه قدم‌ها همان):

```bat
curl.exe -sL https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md -o SKILL.md
curl.exe -sL https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/references/details.md -o references\details.md
```

## روش دستی — بدون ترمینال (اگر هر دو روش خطا دادند)

۱) در Explorer برو به `C:\Users\Saeid\AppData\Local\hermes\hermes-agent\skills`، پوشهٔ `data-storytelling` بساز و داخلش پوشهٔ `references`.
۲) در مرورگر این را باز کن و با `Ctrl+S` در پوشهٔ `data-storytelling` با نام `SKILL.md` ذخیره کن (اگر پسوند `.txt` گرفت، در Folder Options پسوند را نشان بده و `.txt` را پاک کن):
   `https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md`
۳) همین کار برای فایل کمکی در پوشهٔ `references` با نام `details.md`:
   `https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/references/details.md`
۴) در هرمس `/reset` بزن تا اسکیل لود شود، و با `hermes skills list` وارسی کن.

## اگر باز خطا داد

متن دقیق خطای قرمز/سیاه ترمینال و شمارهٔ قدم را بفرست (همان خطایی که روی صفحه می‌آید را کپی کن)؛ بدون متن خطا حدس بعدی فقط تکرار است. چیزهایی که معمولاً دیده می‌شود: `New-Item : ... not recognized` یعنی بلوک PowerShell داخل CMD زده شده؛ `is not recognized as an internal or external command` یعنی CMD داخل PowerShell یا hermes در PATH نیست؛ `Could not create SSL/TLS secure channel` یعنی قدم ۱ روش ۱ را نزده‌ای.
