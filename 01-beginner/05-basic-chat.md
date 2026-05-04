# 📘 Chat အခြေခံ အသုံးပြုခြင်း (Basic Chat)

> **Sources များဖြင့် AI နှင့် စကားပြောခြင်း အခြေခံ**

---

## 💬 Chat Panel ဆိုတာ ဘာလဲ

Chat Panel သည် NotebookLM ၏ **အဓိက အပြန်အလှန် ဆက်သွယ်ရာ** နေရာဖြစ်ပါသည်။ သင့် uploaded sources များကို အခြေခံ၍ AI နှင့် **စကားပြော** နိုင်ပါသည်။

---

## 🎯 Chat အသုံးပြုပုံ

### အဆင့် ၁ - Source ရွေးချယ်ခြင်း
- Sources panel မှ သင် **မေးလိုသော sources** များကို **select** လုပ်ပါ
- Source အားလုံးကို ရွေးချယ်နိုင်သလို **တစ်ခုချင်းစီ** လည်း ရွေးနိုင်ပါသည်

### အဆင့် ၂ - မေးခွန်းမေးခြင်း
- Chat input box တွင် သင့် **မေးခွန်း** ကို type လုပ်ပါ
- **Enter** နှိပ်၍ ပို့ပါ

### အဆင့် ၃ - အဖြေရယူခြင်း
- AI သည် သင့် sources များကို အခြေခံ၍ **ဖြေကြား** ပေးပါမည်
- **Inline citations** ဖြင့် အကိုးအကားများ ပါဝင်ပါမည်

---

## 💡 ထိရောက်သော မေးခွန်းများ မေးနည်း

### ✅ ကောင်းသော မေးခွန်းများ
```
❌ "Summarize this source" (မရေမရာ)
✅ "What are the key findings about dog training in the 'Dog Training 101' document?" (တိကျသည်)

❌ "Tell me about this" (မရေမရာ)
✅ "What are the main arguments for and against remote work in the HR report?" (တိကျသည်)

❌ "What does it say?" (မရေမရာ)
✅ "What methodology was used in the research paper about climate change?" (တိကျသည်)
```

### 🎯 ထိရောက်သော မေးခွန်းပုံစံများ

| ရည်ရွယ်ချက် | မေးခွန်းပုံစံ |
|---|---|
| **အကျဉ်းချုပ်** | "Summarize the main points of [source name]" |
| **နှိုင်းယှဉ်ခြင်း** | "Compare the approaches discussed in Source A and Source B" |
| **ရှင်းလင်းချက်** | "Explain [concept] in simple terms based on the sources" |
| **အကြံပြုချက်** | "What recommendations are made in the report?" |
| **ဒေတာ ထုတ်ယူခြင်း** | "List all the statistics mentioned in the research paper" |
| **အကြောင်းရင်း** | "Why did the author conclude that [statement]?" |

---

## 📌 Source Names ဖြင့် ရည်ညွှန်းခြင်း

Source အများကြီး ရှိပါက **source name** ကို mention လုပ်ခြင်းဖြင့် AI ကို **ပိုမိုတိကျစွာ** ရှာဖွေစေနိုင်ပါသည် -

```
✅ "What are the key findings about dog training in the 'Dog Training 101' document?"
✅ "According to the Q3 financial report, what was the revenue growth?"
✅ "In the lecture notes from Chapter 5, what is discussed about neural networks?"
```

---

## ⚠️ NotebookLM ဖြေမပေးနိုင်သော အခြေအနေများ

| အခြေအနေ | ဖြေရှင်းနည်း |
|---|---|
| **Safety flags** | Source content တွင် sensitive topics ပါဝင်ပါက ဖြေကြားခြင်း မပြုပါ |
| **Unclear phrasing** | မေးခွန်းကို ပိုမိုတိကျစွာ ပြန်လည် ရေးသားပါ |
| **Sources ထဲတွင် မပါ** | Sources ထဲတွင် မပါသော အချက်အလက်ကို ဖြေကြားခြင်း မပြုပါ |

---

## 💡 Tips

- **Suggested questions** များကို အသုံးပြု၍ စတင်နိုင်ပါသည်
- မေးခွန်း **တစ်ခုထက်မက** ဆက်တိုက် မေးနိုင်ပါသည်
- **Follow-up questions** များဖြင့် ပိုမိုနက်ရှိုင်းစွာ လေ့လာနိုင်ပါသည်

---

## ✅ Beginner Level ပြီးဆုံးပါပြီ!

🎉 ဂုဏ်ယူပါတယ်! သင်သည် NotebookLM ၏ **အခြေခံ** များကို သင်ယူပြီး ဖြစ်ပါသည်။

→ [Intermediate Level](../../02-intermediate/README.md) သို့ ဆက်လက်လေ့လာပါ
