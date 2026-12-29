# ZIKR Scent ওয়েবসাইট
`index.html` = পুরো সাইট, `config.js` = Firebase সেটিং। কোনো build লাগে না।

## লাইভ করা (আগে জিপ আনজিপ করুন)
**GitHub + Vercel বা Netlify (ফোন থেকেও হয়)**
1. github.com > New repository > "uploading an existing file" > index.html, config.js, README.md আপলোড > Commit
2. vercel.com > Add New > Project > রিপো Import > Framework: Other > Deploy
   (Netlify হলে: Add new project > Import from GitHub)

**GitHub Pages:** রিপো Settings > Pages > Deploy from a branch > main, /(root) > Save

**Netlify Drop (কম্পিউটারে):** app.netlify.com/drop এ আনজিপ করা ফোল্ডার টেনে ছাড়ুন

## কাস্টমারকে লিংক দেওয়ার আগে (না করলে অর্ডার পাবেন না)
1. console.firebase.google.com > Add project
2. Build > Realtime Database > Create database (locked mode)
3. Build > Authentication > Email/Password চালু > Users > Add user > User UID কপি করুন
4. Realtime Database > Rules এ নিচেরটা বসান (OWNER_UID এর জায়গায় আপনার UID) > Publish

```json
{"rules":{"orders":{".read":"auth.uid === 'OWNER_UID'","$id":{".write":"auth.uid === 'OWNER_UID' || (!data.exists() && newData.exists())",".validate":"auth.uid === 'OWNER_UID' || (newData.hasChildren(['name','phone','addr','items','total','t']) && newData.child('name').isString() && newData.child('name').val().length < 80 && newData.child('phone').val().matches(/^01[3-9][0-9]{8}$/) && newData.child('addr').val().length < 300 && !newData.child('st').exists() && !newData.child('paid').exists())"}}}}
```

5. Database URL (Realtime Database পেজ) আর Web API Key (Project settings) config.js এ বসান
6. অন্য ফোন থেকে টেস্ট অর্ডার দিন, তারপর Admin > Orders এ দেখুন
7. দাম, অফার, ফ্রেগ্রেন্স প্রোফাইল সব নমুনা। আসল তথ্য বসান

## প্রোডাক্ট আপডেট
Admin (পাসওয়ার্ড 12345) এ বদল করুন > "Download products.json" > ফাইলটা GitHub এ index.html এর পাশে আপলোড করুন। না করলে বদল শুধু আপনার ফোনেই থাকবে।

## AI bot ব্লক ও সিকিউরিটি
- `robots.txt`, `vercel.json` (Vercel), `netlify/` ও `_headers` (Netlify) ফাইলগুলো রিপোতে রাখুন।
- এতে পরিচিত AI bot আটকায়। কিন্তু সাধারণ ব্রাউজার সেজে আসা bot বা কপি করা কোড পুরোপুরি আটকানো যায় না।
## অ্যাডমিন লগইন ও পাসওয়ার্ড
- Firebase যুক্ত করলে অ্যাডমিন লগইন = Firebase-এ বানানো ইমেইল ও পাসওয়ার্ড।
- ভুলে গেলে লগইন পেজে "Forgot password" চাপুন, ইমেইলে রিসেট লিংক আসবে। বদলাতে: Site settings > Change password।
- মোবাইল নম্বরে OTP পাঠাতে SMS সার্ভিস লাগে (খরচ আছে), তাই রিসেট হয় ইমেইলে।
## নিজের ডোমেইন
- Vercel: Project > Settings > Domains > Add। Netlify: Domain management > Add a domain।
- ডোমেইন রেজিস্ট্রারের DNS-এ ওরা যে A বা CNAME রেকর্ড দেখায় সেটা বসান। HTTPS নিজে থেকে চালু হয়।

## ক্লায়েন্টকে দেওয়ার আগে
- নমুনা দাম, অফার ও প্রোফাইল বদলে আসল তথ্য দিন।
- Firebase ক্লায়েন্টের নিজের অ্যাকাউন্টে বানান, WhatsApp নম্বর Site settings থেকে দিন।
- config.js আগে ভরে থাকলে নতুন খালি config.js দিয়ে বদলাবেন না।
