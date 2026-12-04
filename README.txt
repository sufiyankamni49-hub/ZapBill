SMART DUKAAN - APK PACKAGE
==========================

Is zip mein kya hai
- index.html, config.js, manifest.json, sw.js, icon-192.png, icon-512.png  -> app ki files
- worker/worker.js -> (optional) chhota AI server, handwriting padhne aur behtar voice ke liye

STEP 1: App ko internet par rakho (free)
1. Zip ko khol kar "worker" folder aur README ko chhod kar baaki saari files ek folder mein rakho.
2. Netlify Drop (app.netlify.com/drop) ya Cloudflare Pages ya GitHub Pages par wo folder upload karo.
3. Aapko ek link milega, jaise https://smartdukaan.netlify.app. Isse Chrome mein kholkar check karo.
   (Link https:// wala hi hona chahiye, tabhi mic chalega.)

STEP 2: Link se APK banao
1. pwabuilder.com kholo, apna link daalo, Start dabao.
2. "Package for stores" -> Android -> Generate. Zip download hoga, usme .apk file hogi.
3. APK phone mein kholkar install karo (Unknown sources allow karna padega).
4. Pehli baar mic dabane par Android mic ki permission poochega -> Allow karo.

Mic bina server ke bhi chalta hai (Chrome ki bol-kar-likhne wali suvidha, internet chahiye).
Bolne ka tareeka (bina AI ke bhi samajhta hai):
   "naam Ramesh mobile 9876543210 chawal 55 cheeni 46 tel 140 udhar"
   "Suresh ka bill 2 kg chawal 110 sugar 46 cash"
- naam: "naam Ramesh" ya "Ramesh ka bill" bolo (ek shabd).
- mobile 10 ank, saman ke baad uska poora paisa, aakhir mein cash / upi / udhar.
Agar AI server laga hai to koi bhi tarah bolo, wo samajh lega.

STEP 3 (optional): AI server - handwriting padhne ("Read" button) aur "Ask AI" chatbot ke liye
1. console.anthropic.com par account banao, API key banao (paise yahin se katenge).
2. dash.cloudflare.com -> Workers & Pages -> Create Worker -> "worker/worker.js" ka code paste karo -> Deploy.
3. Worker > Settings > Variables mein ye daalo:
     ANTHROPIC_API_KEY = (aapki key, Secret rakho)
     APP_KEY           = koi bhi password, jaise sd-1234-xyz
4. Worker ka link copy karo, config.js mein likho:
     window.CONFIG={API_URL:"https://aapka-worker.workers.dev",APP_KEY:"sd-1234-xyz"};
5. Files dobara upload karo. APK dobara banane ki zarurat nahi, app apne aap naya le leta hai.
Model ke naam worker.js mein diye hain (claude-sonnet-5-5 tasveer ke liye, claude-haiku-5-5 text ke liye).
Anthropic console mein check kar lo ki ye naam chalu hain, warna MODEL_TEXT / MODEL_IMAGE variable se badlo.

DHYAN RAKHNE WALI BAATEIN
- Bills, stock, udhar aur credit abhi sirf us phone mein save hote hain. Phone/app ka data clear hone par ud sakte hain.
  Cloud backup aur asli login (OTP) ke liye alag server chahiye.
- Credit aur tokens abhi demo hain, asli payment (UPI/Razorpay) jodna baaki hai.
- config.js mein APP_KEY app ke andar dikhta hai, isliye ye sirf halki suraksha hai. Zyada logon ke liye har dukaan ka login aur limit server par lagao.
- Asli AI use par paise lagte hain, Worker par request-limit zarur lagao.

ASK AI CHATBOT
- Menu (3 lines) -> Ask AI. Bikri, udhar, stock, bill ke sawal pooch sakte ho. Jawab sirf dukaan ke data se aata hai.
- Sawal poochne par dukaan ka data (grahak ke naam, mobile, bills) AI ko bheja jata hai. Ye jaankari customers ko batakar hi use karo.

GEMINI KEY (bina Worker ke, sabse aasaan)
1. aistudio.google.com se Gemini API key banao.
2. App mein Menu (3 lines) -> Profile -> sabse neeche "Smart Dukaan v1.0" par 7 baar jaldi-jaldi dabao -> "Developer settings" khulta hai.
3. Key paste karo -> Save key -> Test. Key sirf us phone mein rehti hai aur dobara screen par nahi dikhti.
4. Isi page par 4 ank ka PIN laga sakte ho, taaki koi aur ye page na khol sake.
5. Model ka naam badal sakte ho (default gemini-2.5-flash). Naam aur free limit Google ki site par dekh lena.
Dhyan: ye key us phone ke browser mein save hoti hai. Agar app doosre dukandaaron ko do, to apni key unke app mein mat daalo, har kisi ko apni key ya server do.
Ask AI aur Read dono sawal/tasveer Google ko bhejte hain.
