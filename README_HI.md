# Shree Hari Jewellers – Website v2

## Added features
- Gold Jewellery aur Silver Jewellery ke alag public catalogue tabs.
- Owner panel se product photo upload, metal, category, price aur description.
- Daily report: selected date ke orders, booked value, deposits received, balance due.
- Monthly report: selected month ke same four totals.
- Customer orders: customer name/mobile, Gold/Silver, item type, total, deposit, balance, status.
- Customer order lookup, WhatsApp contact, mobile responsive design.

## A. Supabase backend setup (required)
1. Supabase.com par account banayein aur New Project create karein.
2. Project ke SQL Editor mein `supabase.sql` file ka poora code paste karke Run karein.
3. Authentication > Users mein apna owner email/password user create karein. Public sign-up disable rakhein.
4. Storage > New bucket mein `jewellery` naam ka bucket banayein. Catalogue photos ko public read karne ke liye bucket public rakhein. Upload/delete permissions sirf owner account ko dein.
5. Project Settings > API se Project URL aur anon/public key copy karein. ` .env.example` ko `.env` naam se copy karein; values fill karein. `service_role` key kabhi bhi frontend mein mat daalein.

## B. Website local preview
Computer par project folder open karein. Node.js LTS install ho. Terminal mein:
`npm install`
`npm run dev`
Terminal ka local URL browser mein kholein.

## C. Netlify par live karna (new website)
1. ZIP extract karein.
2. Folder ko GitHub repository mein upload karein (GitHub par New repository > upload files).
3. Netlify.com > Add new site > Import an existing project > GitHub repository select karein.
4. Build command `npm run build`, Publish directory `dist`.
5. Netlify Site configuration > Environment variables mein:
   - `VITE_SUPABASE_URL` = Supabase Project URL
   - `VITE_SUPABASE_ANON_KEY` = Supabase anon/public key
   - `VITE_WHATSAPP_NUMBER` = country code ke saath WhatsApp number, jaise 91XXXXXXXXXX
6. Deploy site dabayein. Environment variables add/change karne ke baad redeploy karein.
7. Netlify aapko `your-site-name.netlify.app` URL dega. Apna custom domain baad mein Domain management se connect kar sakte hain.

## D. Baad mein stock/catalogue photos upload kaise karein
1. Live website kholein, Owner Management > Open Owner Panel.
2. Apne owner email/password se login karein.
3. Catalogue upload form mein Design name likhein.
4. Metal mein Gold ya Silver choose karein.
5. Category choose karein (Ring, Necklace, Earrings, Bangles, Mangalsutra, Other).
6. Price optional hai. Photo choose karein; Description mein weight, purity, item code, etc. likh sakte hain.
7. Upload design dabayein. Photo Storage mein save hogi aur public catalogue mein dikhne lagegi.
8. Har item ke liye repeat karein. Achhi roshni mein clear, plain background wali photos use karein.

## E. Reports kaise dekhein
Owner Panel > login > Daily Sales Report mein date select karein. Monthly Sales Report mein month select karein. Report orders ki `created_at` date ke basis par booked value, received deposits aur outstanding balance dikhati hai. Yeh cash accounting/tax ledger ka replacement nahi hai.

## Important security before public launch
Current customer lookup mobile number se hai, isliye ise public production mein secure nahi maana ja sakta. Kisi ko number pata ho to woh order lookup try kar sakta hai. Public launch se pehle OTP verification (SMS provider) ya random private order access code implement karwayein. Supabase RLS aur Storage policies ko technical person se audit karwayein. Owner ke liye strong password aur 2FA enable karein.

## Design reference
Yeh functional starter hai, supplied Netlify preview ka pixel-perfect clone hone ka claim nahi karta. Exact same visual banane ke liye reference page ke full-page screenshots/logo/assets aur exact text chahiye.
