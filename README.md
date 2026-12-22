# Main Character Mode (মোবাইল effects page)

ফোনের browser-এ camera চালিয়ে ৮টা superpower effect, vanish আর video record করার page।
সব processing ফোনেই হয়। Video কোথাও upload হয় না। শুধু হাত/মুখ চেনার model প্রথমবার internet থেকে নামে।

## কীভাবে খুলবে

Camera-র জন্য page-টা **HTTPS link** থেকে খুলতে হবে, অথবা computer-এ localhost থেকে।
সরাসরি file (`file://`) থেকে খুললে Android Chrome সাধারণত camera দেবে না।
তাই `index.html` কোনো HTTPS hosting-এ (যেমন Cloudflare Pages) তুলে সেই link ফোনে খোলো।

## ব্যবহার

1. "Camera চালু করো" চাপো, permission দাও।
2. ফ্রেম থেকে সরে যাও, "খালি background ধরো" চাপো। এটাই vanish-এর পেছনের দৃশ্য।
3. ফ্রেমে ফিরে এসো। Power বেছে "Power চালাও" চাপো, অথবা gesture দেখাও (প্রায় আধা সেকেন্ড ধরে রাখো)।
4. ফিরে আসতে "ফিরে আসো" চাপো অথবা thumbs up দেখাও।
5. "Record শুরু" চাপলে canvas-এর video record হবে। থামালে download/share করা যাবে।
   Record-এ শব্দ থাকবে না।

## ৮টা power আর gesture

| Power | Gesture | Vanish |
|---|---|---|
| Optic Blast | দুই আঙুল V | চোখ থেকে লাল blast, পুড়ে অদৃশ্য |
| Steel Mask | মুষ্টি (fist) | ইস্পাতের মুখোশ, সবুজ আগুনের বলয় গ্রাস করে |
| Sorcerer Portal | খোলা হাতের তালু | কমলা portal-এ ঘুরতে ঘুরতে ঢুকে যাওয়া |
| Telepath Fade | এক আঙুল point | কপাল থেকে ঢেউ, ঝাপসা হয়ে মিলিয়ে যাওয়া |
| Claw Slashes | তিন আঙুল | তিনটা claw দাগ, টুকরো হয়ে সরে যাওয়া |
| Bifrost Beam | বুড়ো আঙুল + তর্জনী L | রংধনু beam-এ উপরে উঠে যাওয়া |
| The Snap | Pinch (আঙুল চিমটি) | উপর থেকে ছাই হয়ে ঝরে পড়া |
| Gold Rings | OK sign | সোনালি বলয়, ঝিলমিল করে মিলিয়ে যাওয়া |

## সীমা

- এটা Google Meet-এর ভেতরে live চলবে না। Android Chrome-এ extension চলে না,
  Meet app-এর camera বদলানো যায় না। Record করা video Meet-এ share করা যাবে।
- Gesture আর person কাটা (segmentation) আলো আর ফোনের শক্তির উপর নির্ভর করে।
  Model না নামলে tap বোতামে সব power তবু চলবে, vanish কম পরিষ্কার হবে।
- Background ধরার সময় ফ্রেমে কেউ থাকলে vanish-এর পর তার ছায়া দেখা যাবে।

## নতুন 3D আর animation (v2)

- Three.js দিয়ে আসল 3D layer: প্রতিটা power-এর নিজের 3D particle (ছাই, স্ফুলিঙ্গ,
  Bifrost কণা), ঘূর্ণায়মান সোনালি torus ring, ঘূর্ণি portal (spiral shader),
  রংধনু Bifrost cylinder (shader), ধাতব claw blade, ইস্পাতের মুখোশের wireframe shell
  আর সবুজ আগুনের বলয়, চোখ থেকে 3D cone blast, কপাল থেকে 3D telepath ring।
- মুখ/হাতের অবস্থান অনুযায়ী camera parallax নড়ে, গভীরতা বোঝা যায়।
- Power বেছে রাখলেই চারপাশে সেই power-এর রঙের energy aura ঘোরে, হাতের কাছে কণা জমে।
- Vanish শুরুতে screen shake, রঙিন flash, chromatic aberration; ফিরে আসাতেও flash আর কণা বিস্ফোরণ।
- Camera চালুর পর animated title intro আসে।
- Record করা video-তে 3D layer সহ পুরো দৃশ্যই থাকে।
- ফোন ধীর হলে quality নিজে high থেকে medium/low-এ নেমে যায় (particle কমে)।
  "3D effect" বোতামে 3D বন্ধও করা যায়। Three.js না নামলে আগের 2D effect দিয়েই সব চলবে।
