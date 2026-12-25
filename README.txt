ডিলার সহায়ক — GitHub জিপ
সব ফাইল একসাথে GitHub repo-র root-এ আপলোড করুন: index.html, manifest.json, sw.js, icon-192.png, icon-512.png
আগের পুরোনো ফাইল থাকলে Replace করুন।

বাকি ২টা কাজ অ্যাকাউন্ট থেকে একবার করতে হবে (কোডে করা যায় না):
1) Firebase 404: console.firebase.google.com > dealer-sohayok > Firestore Database > Create database > Production mode > Enable. তারপর Rules-এ লগইন করা ব্যবহারকারীর অনুমতি দিন।
   Authentication > Sign-in method > Anonymous > Enable (কোড anonymous token ব্যবহার করে)।
2) Drive সাদা পেজ: Google Cloud Console > APIs & Services > Credentials > OAuth client > Authorized JavaScript origins-এ আপনার GitHub ঠিকানা যোগ করুন, যেমন https://USERNAME.github.io
   OAuth consent screen-এ নিজের Gmail Test user হিসেবে যোগ করুন।
