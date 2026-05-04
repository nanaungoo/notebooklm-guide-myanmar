# 📘 Sources ထည့်သွင်းခြင်း (Adding Sources)

> **NotebookLM သို့ အမျိုးမျိုးသော sources များ ထည့်သွင်းနည်း**

---

## 📋 Supported Source Types

### 📄 Document Files
| Format | Extension | မှတ်ချက် |
|---|---|---|
| PDF | `.pdf` | Standard PDF files |
| Microsoft Word | `.docx` | Word documents |
| Text | `.txt` | Plain text files |
| Markdown | `.md` | Markdown files |
| CSV | `.csv` | Comma-separated values |
| PowerPoint | `.pptx` | Presentation files |
| ePub | `.epub` | E-book format |

### ☁️ Google Workspace
| Format | ကန့်သတ်ချက် |
|---|---|
| **Google Docs** | ကန့်သတ်ချက် မရှိ |
| **Google Slides** | Slides ၁၀၀ အထိ |
| **Google Sheets** | 100k tokens အထိ |

### 🌐 Web & Media
| Format | ကန့်သတ်ချက် |
|---|---|
| **Web URLs** | HTML text content သာ import (images/videos မပါ) |
| **YouTube URLs** | Public videos with captions သာ |
| **Audio files** | MP3, WAV, M4A, OGG, FLAC အပါအဝင် |
| **Images** | JPG, PNG, WEBP, HEIC, GIF, BMP အပါအဝင် |

### ✍️ Manual Input
- **Copy-paste text** - လက်ဖြင့် ထည့်သွင်းခြင်း
- Title ကို ဖန်တီးစဉ်မှာ ပြင်ဆင်နိုင်သည်

---

## 📁 Google Drive မှ Import လုပ်ခြင်း

### အဆင့်ဆင့်
1. Sources panel တွင် **+ Add** ခလုတ်ကို နှိပ်ပါ
2. **Google Drive** tab ကို ရွေးချယ်ပါ
3. သင့် Drive မှ လိုအပ်သော **file** ကို ရွေးချယ်ပါ
4. **Import** ခလုတ်ကို နှိပ်ပါ

### အရေးကြီးသော အချက်များ
- NotebookLM သည် Drive ရှိ မူရင်းဖိုင်ကို **ဖျက်/ပြင်** မရပါ
- Import လုပ်သောအခါ **copy** တစ်ခု ဖန်တီးပြီး အသုံးပြုပါသည်
- မူရင်းဖိုင် ပြောင်းလဲပါက **manually re-sync** လုပ်ရပါမည်
- Footnotes နှင့် comments များကို **import မလုပ်ပါ**
- Google Docs/Sheets ရှိ **multiple tabs** ကို source တစ်ခုအဖြစ် ပေါင်းယူပါသည်

---

## 🌐 Web URL မှ Import လုပ်ခြင်း

1. Sources panel တွင် **+ Add** ခလုတ်ကို နှိပ်ပါ
2. **Web URL** field တွင် link ကို ထည့်ပါ
3. URLs အများကြီးထည့်ပါက **space သို့မဟုတ် new line** ဖြင့် ခွဲပါ

> **ကန့်သတ်ချက်** - HTML webpage ၏ **text content** သာ scrape လုပ်ပါသည်။ Images, embedded videos, paywalled content များ မပါဝင်ပါ။

---

## 🎥 YouTube URL မှ Import လုပ်ခြင်း

### လိုအပ်ချက်များ
- **Public video** ဖြစ်ရမည်
- **Captions** ရှိရမည် (user-uploaded သို့မဟုတ် auto-generated)
- 72 နာရီအတွင်း upload လုပ်ထားသော video များ **မရ** နိုင်ပါ
- စကားမပြောသော videos များ **မပံ့ပိုးပါ**

### အဆင့်ဆင့်
1. YouTube video URL ကို **copy** လုပ်ပါ
2. Sources panel တွင် **+ Add** → **YouTube URL** ကို ရွေးပါ
3. URL ကို **paste** လုပ်ပြီး **Import** နှိပ်ပါ

> **Note** - Video ၏ **text transcript** ကိုသာ import လုပ်ပါသည်။ Video ကိုယ်တိုင် မဟုတ်ပါ။

---

## 🎵 Audio File Import

### Supported Audio Formats
```
3g2, 3gp, aac, aif, aifc, aiff, amr, au, avi, cda,
m4a, mid, mp3, mp4, mpeg, ogg, opus, ra, ram, snd,
wav, wma
```

### အဆင့်ဆင့်
1. Sources panel တွင် **+ Add** ခလုတ်ကို နှိပ်ပါ
2. **Audio file** ကို upload လုပ်ပါ
3. Audio ကို import စဉ်မှာ **transcribe** လုပ်ပြီး text source အဖြစ် သိမ်းဆည်းပါသည်

> **မှတ်ချက်** - Audio quality နိမ့်ပါက import **မအောင်မြင်** နိုင်ပါ။ စကားမပြောသော audio များ မပံ့ပိုးပါ။

---

## 🔍 Source ကို အကျဉ်းချုပ်ခြင်း (Summarize)

NotebookLM တွင် source အကျဉ်းချုပ်ရန် **နည်းလမ်း ၂ ခု** ရှိပါသည် -

### နည်းလမ်း ၁ - Chat မှ တိုက်ရိုက်
- Chat panel တွင် source ရဲ့ specific topics အကြောင်း **မေးပါ**
- ဥပမာ - "Dog Training 101 စာရွက်ထဲက key findings တွေ ဘာတွေလဲ"

### နည်းလမ်း ၂ - Source Guide
- Source viewer တွင် **"Open source"** ကို နှိပ်ပါ
- **Auto-generated summary** ကို Source Guide ထဲတွင် တွေ့ရပါမည်

---

## ✅ နောက်တစ်ဆင့်

→ [Chat အခြေခံ အသုံးပြုခြင်း](./05-basic-chat.md) သို့ ဆက်လက်လေ့လာပါ
