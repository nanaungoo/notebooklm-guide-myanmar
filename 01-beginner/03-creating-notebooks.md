# 📘 Notebook ဖန်တီးခြင်း (Creating Notebooks)

> **Notebook အသစ်တစ်ခု ဖန်တီးပြီး စတင် အသုံးပြုခြင်း**

---

## 📔 Notebook ဆိုတာ ဘာလဲ

NotebookLM တွင် **Notebook** ဆိုတာ သင့်ရဲ့ **sources စုစည်းမှု** ဖြစ်ပါသည်။ Project တစ်ခုအတွက် သက်ဆိုင်ရာ sources များကို **စုစည်း** ထားသော နေရာဖြစ်ပါသည်။

> **အရေးကြီးသော အချက်** - Notebook တစ်ခုချင်းစီသည် **independent** ဖြစ်ပါသည်။ NotebookLM သည် notebooks အမျိုးမျိုးရှိ information များကို **တစ်ပြိုင်နက်** access မလုပ်နိုင်ပါ။

---

## 🚀 Notebook အသစ် ဖန်တီးခြင်း

### အဆင့် ၁ - စတင်ခြင်း
1. [notebooklm.google.com](https://notebooklm.google.com/) သို့ သွားပါ
2. **"Create new notebook"** ခလုတ်ကို နှိပ်ပါ

### အဆင့် ၂ - Source ထည့်သွင်းခြင်း
3. Pop-up window တွင် **"Upload a source"** ကို ရွေးချယ်ပါ
4. သင်ထည့်သွင်းလိုသော **source** ကို ရွေးချယ်ပါ

```
Source ထည့်သွင်းနိုင်သော နည်းလမ်းများ:
├── 📄 Upload from computer (PDF, DOCX, TXT, etc.)
├── 📁 Import from Google Drive (Docs, Slides, Sheets)
├── 🌐 Web URL ထည့်သွင်းခြင်း
├── 🎥 YouTube URL ထည့်သွင်းခြင်း
├── 🎵 Audio file upload
├── 🖼️ Image upload
└── 📝 Copy-paste text
```

### အဆင့် ၃ - စတင် အသုံးပြုခြင်း
5. Source ထည့်သွင်းပြီးပါက -
   - **Chat panel** တွင် AI-generated summary ကို မြင်ရပါမည်
   - **မေးခွန်းများ** မေးမြန်းနိုင်ပါပြီ
   - **Studio panel** တွင် output artifacts များ ဖန်တီးနိုင်ပါပြီ

---

## 🔗 Gemini Apps မှ Notebook ဖန်တီးခြင်း

**Gemini Apps** မှလည်း Notebook အသစ် ဖန်တီးနိုင်ပါသည်။ Gemini ဖြင့် chat လုပ်ရင်း notebook ကို context အဖြစ် ထည့်သွင်းနိုင်ပါသည်။

---

## 📊 Source Organization

Source ၅ ခုနှင့်အထက် ရှိပါက NotebookLM က **auto-label** နှင့် **categorize** လုပ်ပေးပါသည် -

| လုပ်ဆောင်ချက် | ဖော်ပြချက် |
|---|---|
| **Auto-label** | Source များကို topic အလိုက် အလိုအလျောက် label တပ်ပေးခြင်း |
| **New label** | Label အသစ် ထည့်သွင်းခြင်း |
| **Rename label** | Label အမည် ပြောင်းလဲခြင်း |
| **Delete label** | Label ကို ဖျက်ခြင်း |
| **Move sources** | Source များကို label အမျိုးမျိုးသို့ ရွှေ့ခြင်း |

---

## ✅ နောက်တစ်ဆင့်

→ [Sources ထည့်သွင်းခြင်း](./04-adding-sources.md) သို့ ဆက်လက်လေ့လာပါ
