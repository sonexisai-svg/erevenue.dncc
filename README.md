# erevenue.dncc

ঢাকা উত্তর সিটি কর্পোরেশন (Dhaka North City Corporation) — ই-ট্রেড লাইসেন্স সাইট।

## ব্যবহার
* সাইট: <https://sonexisai-svg.github.io/erevenue.dncc/> → অটো `dncc.html` পেজে যায়
* লাইসেন্স পেজ: `dncc.html` · PDF: `trade-license-verified.pdf`
* ফর্ম: `form.html` (প্রিভিউ/প্রিন্ট/ডাউনলোড)

## QR স্ক্যান করলে যে লিংক খোলে
```
https://sonexisai-svg.github.io/erevenue.dncc/Tradelicense/rpt_TradeLicense_tinyurl_print.aspx?id=3567e8fb-c6cc-4438-906c-167f94fa65cf&printtype=NeXkBraCDImscYBi0YVrYN%3D%3D&transactionno=U1PL3AzfPct1URZtsySuz4GZkZoN8DyOVbC7YsdjU3x%3D
```
মূল gov.bd লিংকের **হুবহু একই path ও token** — শুধু ডোমেইনটার বদলে এই ফ্রি সাইট
(`sonexisai-svg.github.io/erevenue.dncc`) বসানো হয়েছে।

চেক পেজের ফাইল: `Tradelicense/rpt_TradeLicense_tinyurl_print.aspx/index.html`
(পুরনো শর্ট লিংক `verify.html?id=<লাইসেন্স>&sig=<স্বাক্ষর>`-ও কাজ করে।)

## এই রিপো চালু করার নিয়ম
1. GitHub-এ **নতুন রিপো**: নাম `erevenue.dncc` (Public) — username `sonexisai-svg`
2. এই ফোল্ডারের **সব ফাইল** (`.github` ফোল্ডারসহ) আপলোড করুন
3. রিপো → *Settings → Pages → Source*: **GitHub Actions**
4. লাইভ হবে: <https://sonexisai-svg.github.io/erevenue.dncc/>

### অথবা git দিয়ে (`.github` ফোল্ডারসহ সবকিছু যাবে)

```bash
cd github-sites/erevenue.dncc
git init && git add -A && git commit -m "licence site"
git branch -M main
git remote add origin https://github.com/sonexisai-svg/erevenue.dncc.git
git push -u origin main
```

QR-এর লিংক এই রিপোর জন্যই বানানো — বদলানোর দরকার নেই।
