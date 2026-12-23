# เช็กลิสต์ย้ายอีเมล: Google Workspace → Zoho Mail Lite

โดเมน: `stnprosupply.com` · กล่องอีเมล: `sales@stnprosupply.com`
อัปเดตล่าสุด: 23 ธ.ค. 2026

> ไฟล์นี้ไม่มีรหัสผ่านหรือคีย์ใดๆ อย่าเขียนรหัสผ่าน App Password หรือไฟล์ JSON key ลงในไฟล์นี้

## สถานะปัจจุบัน

- [x] สมัครบัญชี Zoho (เจ้าของบัญชี Super Admin)
- [x] ยืนยันโดเมนที่ Cloudflare (TXT)
- [x] สร้างกล่อง `sales@stnprosupply.com` ใน Zoho
- [x] สลับ MX / SPF / DKIM มา Zoho ที่ Cloudflare
- [x] ทดสอบรับ-ส่งอีเมลผ่านแล้ว
- [x] ตั้ง Email Migration (IMAP, `imap.gmail.com`, 993/SSL) และกด Start
- [x] ย้ายอีเมลเสร็จ (IMAP, 20,773 ฉบับ, Zoho ใช้ 38.85 GB จาก 60 GB)
- [x] `stnprosupply@gmail.com` ฟอร์เวิร์ดสำเนาเข้า `sales@` (Zoho) แล้ว ทดสอบผ่าน
- [x] โอนโดเมนจาก Squarespace/Google ไป Cloudflare Registrar เสร็จ (หมดอายุ 2 มิ.ย. 2028)
- [x] เพิ่ม DMARC (`p=none`) ที่ Cloudflare
- [x] เปิด 2FA ที่ Zoho และ Cloudflare
- [x] ทดสอบส่ง-รับอีเมล `sales@` ไป-กลับผ่านหมด (หลังโอนโดเมน)
- [x] ตรวจสวิตช์ Auto-renew ใน Cloudflare ว่าเป็น On (เปิดแล้ว)
- [ ] รันคู่ Zoho กับ Workspace ถึงประมาณ 6 ม.ค. 2027

## ค่าใช้จ่ายที่ตรวจพบ (อ้างอิง)

| รายการ | ค่าใช้จ่าย |
|---|---|
| Google Workspace Business Standard (1 ผู้ใช้) | ฿650 ต่อเดือน (ตัดอัตโนมัติ) |
| โดเมน stnprosupply.com (Squarespace ผ่าน Google) | ต่อปีละครั้ง ยอดไม่ระบุในอีเมล · ใช้ได้ถึง 26 พ.ค. 2027 |
| Railway (ใบเสร็จมาที่ sales@) | เดิมราว $10 ต่อเดือน · ผู้ใช้แจ้งว่าไม่ใช้และยกเลิกแล้ว (ใบเสร็จล่าสุดใน Workspace คือ 10 ก.ย. 2026) |
| Vercel | ดูเหมือนแพ็กเกจฟรี |
| Zoho Mail Lite (เป้าหมาย) | ราว $1 ต่อผู้ใช้ต่อเดือน (ตรวจราคาจริงหน้าสั่งซื้อ) |

## ขั้นที่ 1: ระหว่างรอย้าย

- [x] เปิด 2FA ที่บัญชี Zoho และตั้งอีเมลกู้คืนเป็น `stnprosupply@gmail.com`
- [x] เพิ่ม DMARC ที่ Cloudflare → DNS: TXT ชื่อ `_dmarc` ค่า `v=DMARC1; p=none; rua=mailto:sales@stnprosupply.com`
- [ ] ใน Gmail (Workspace) → Settings → Labels ติ๊ก **Show in IMAP** ให้ป้ายกำกับสำคัญ (Enquiry, invoice, PO, Quotation, Shopee/Order ฯลฯ) ถ้ายังไม่ได้ทำ
- [x] ตรวจสถานะที่ Zoho → Email Migration → แท็บ Users (Completed)

## ขั้นที่ 2: ตรวจหลังย้ายเสร็จ

- [ ] เทียบจำนวนอีเมลคร่าวๆ Gmail เดิมกับ Zoho (Inbox, Sent)
- [ ] ค้นอีเมลสำคัญใน Zoho (ใบแจ้งหนี้ Workspace, อีเมลลูกค้า, ใบเสร็จ Railway)
- [ ] ตรวจ Inbox ใน Workspace ว่ามีอีเมลตกค้างช่วงสลับ DNS ไหม ถ้ามีให้ย้ายซ้ำหรือส่งต่อ
- [ ] ทดสอบส่งจาก Zoho ไป Gmail ส่วนตัว ดู Show original ว่า SPF / DKIM / DMARC = PASS

## ขั้นที่ 3: เปลี่ยนอีเมลตามบริการต่างๆ (หรือยืนยันว่ารับอีเมลได้)

ลำดับตามความสำคัญ ติ๊กเมื่อเข้าสู่ระบบและรับรหัสยืนยันได้ผ่าน Zoho

**การเงิน / ความปลอดภัยสูง**
- [ ] Binance
- [ ] TradingView
- [ ] Link (Stripe)
- [ ] Signum.money

**โครงสร้างพื้นฐานและบริการที่เสียเงิน**
- [x] Squarespace: เปลี่ยนล็อกอินจาก Sign in with Google เป็นอีเมลปกติแล้ว
- [x] Squarespace: เปิด 2FA แล้ว
- [ ] Squarespace: ตรวจว่าไม่มีบริการค้าง ถ้าไม่ใช้ให้ปิดบัญชี (หลังช่วงรันคู่)
- [x] Vercel: โปรเจกต์ stn-website ผูกโดเมน stnprosupply.com เว็บตอบจาก Vercel ปกติ แผน Hobby (ฟรี) โดเมนจดที่ Cloudflare จึงไม่ต้องย้ายอะไร (ตามที่ผู้ใช้สั่งติ๊ก; 2FA/passkey และอีเมลบัญชีผู้ใช้ตรวจเอง)
- [x] Railway: ไม่ใช้แล้ว และยกเลิกแล้ว (ถ้าสะดวก ตรวจ Billing ว่าเป็นแผนฟรี และลบบัญชีที่ค้าง)
- [x] GitHub บัญชี `Tophunkf9` (repo stnflow): เปิด 2FA แล้ว
- [ ] GitHub บัญชี `Tophunk386` (อีเมลผูก sales@): ตรวจว่ายังใช้อยู่ไหม, เปิด 2FA หรือปิดบัญชีถ้าไม่ใช้
- [ ] Make.com / n8n
- [ ] Notion / ngrok / Postman

**บริการ API และเครื่องมือ AI**
- [ ] Brave Search API, SerpApi, Twelve Data, EOD Historical Data
- [ ] Together AI, fal.ai, Grabz.it, Qoder, Manus, xAI, Anthropic, Octobot
- [ ] ตัวไหนเลิกใช้แล้ว ให้ยกเลิกบัญชีแทนการย้ายอีเมล

**อื่นๆ**
- [ ] TikTok, Shopee, Coursera, AVG, Explorium

## ขั้นที่ 4: ก่อนยกเลิก Workspace

- [ ] ส่งออก Drive และ Calendar ด้วย Google Takeout (ถ้าใช้งาน)
- [x] **ย้ายโดเมนออกจากผู้ขายต่อของ Google** (โอนไป Cloudflare แล้ว) ไปอยู่กับ Squarespace Domains หรือผู้จดทะเบียนอื่นที่คุณควบคุมเอง (ตรวจที่ admin.google.com → Domains ว่าโดเมนอยู่กับใคร) ห้ามข้ามขั้นนี้ ไม่งั้นอาจเสียการควบคุมโดเมนและเว็บล่ม
- [x] ยืนยันว่า DNS ที่ Cloudflare ไม่ถูกกระทบ (A/CNAME ของ Vercel ใช้งานได้ปกติ)
- [ ] ใช้ Zoho ควบคู่กับ Workspace อีก 1–2 สัปดาห์เพื่อกันของตกหล่น

## ขั้นที่ 5: ยกเลิกหรือลดแพ็กเกจ Workspace

- [ ] ลบ `include:_spf.google.com` ออกจากเรคคอร์ด SPF หลังยกเลิก Workspace
- [ ] ลดเป็น Business Starter ชั่วคราว (ถ้ายังลังเล) หรือยกเลิกทั้งหมด
- [ ] เลือก Export ข้อมูลก่อนยืนยัน
- [ ] ตรวจรอบบิลถัดไปว่าไม่มีการตัดเงินซ้ำ

## ขั้นที่ 6: ล้างสิทธิ์ที่ไม่ใช้แล้ว (ทำได้ทันที)

- [ ] admin.google.com → Security → API controls → Domain-wide Delegation → ลบรายการ `zoho-migration@…` (Client ID 110185507798813056913)
- [ ] ลบไฟล์ JSON key ที่ดาวน์โหลดไว้ในเครื่อง
- [ ] ลบโปรเจกต์ `zoho-migration` ใน Google Cloud (IAM & Admin → Settings → Shut down)
- [ ] ลบ App Password ที่สร้างให้ Zoho ที่ myaccount.google.com/apppasswords
- [ ] ตรวจรายการ Domain-wide Delegation เดิม "Data Migration (New)" (Client ID 117828710807211468355) ว่ามาจากใคร ถ้าไม่ใช่ของคุณ พิจารณาลบ

## ขั้นที่ 7: ปรับเว็บ (ถ้าต้องการ)

- [ ] เปลี่ยนอีเมลติดต่อบนเว็บเป็น `sales@stnprosupply.com`: ตัวแปร `EMAIL` ใน `src/components/stn-site.tsx`, ข้อมูลองค์กรใน `src/app/[lang]/layout.tsx`, และ `public/llms.txt`
- [ ] ยืนยันอีเมลใหม่กับ FormSubmit (ลิงก์ยืนยันครั้งแรก) ก่อนใช้งาน
- [ ] ทดสอบส่งฟอร์มเสนอราคา

## หมายเหตุความเสี่ยง

- ห้ามกด Cancel domain billing หรือ Complete email setup ใน Google Admin
- ห้ามยกเลิก Workspace ก่อนโดเมนถูกย้ายไปอยู่ในบัญชีที่คุณควบคุมเอง
- อย่าเก็บรหัสผ่านหรือคีย์ในเอกสารนี้
- ตัวเลขราคาเป็นค่าประมาณ ตรวจหน้าราคาจริงก่อนตัดสินใจ
