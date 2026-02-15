# CMTN Group UX/UI Blueprint (Corporate + POS + Service Platform)

เอกสารนี้เป็นภาพรวมการออกแบบ UX/UI สำหรับเว็บไซต์และระบบธุรกิจของ **CMTN Group** ที่รวมทั้งเว็บไซต์บริษัท, POS, ระบบบริการหลังการขาย, ระบบจองบริการ, Line OA/Chatbot และระบบสรุปยอดจาก Live สดไว้ในแพลตฟอร์มเดียว

---

## 1) Product Vision

**เป้าหมายหลัก**
- ทำเว็บไซต์ให้เป็นมากกว่า “Company Profile” แต่เป็น **Digital Service Hub**
- รวมข้อมูลลูกค้า การขาย การบริการ และการสื่อสารไว้ในระบบเดียว
- สร้างประสบการณ์ลูกค้าที่ต่อเนื่องตั้งแต่ก่อนซื้อ → ซื้อ → หลังการขาย

**Value Proposition**
- ลูกค้า: เข้าถึงบริการได้ง่าย จองงาน/ติดตามสถานะได้เอง
- ทีมขาย: เชื่อม Live + POS ได้เร็ว ลดงานสรุปมือ
- ทีมบริการ: จัดคิวงาน ติดตาม SLA และส่งอัปเดตอัตโนมัติ
- ผู้บริหาร: มองภาพรวมยอดขาย/บริการแบบเรียลไทม์

---

## 2) Core Modules

### 2.1 Corporate Site
**หน้าหลักที่ต้องมี**
- Home
- About (บริษัท/ทีม)
- Solutions / Services
- Portfolio / Case Studies
- News / Insights
- Contact + Request Demo

**UX Requirements**
- Responsive (Mobile-first)
- SEO-friendly (Structured heading, metadata, performance)
- รองรับ 2 ภาษา (TH/EN)
- CTA ชัดเจน: “ขอเดโม”, “เริ่มใช้งาน”, “ติดต่อทีมขาย”

### 2.2 Membership System
**ฟังก์ชันหลัก**
- สมัคร/ล็อกอิน: อีเมล, เบอร์โทร, Google/Facebook/Line
- จัดการโปรไฟล์ลูกค้า และข้อมูลธุรกิจ
- สิทธิ์การใช้งานตาม Role
  - Customer
  - Staff
  - Admin
  - Partner
- ประวัติการซื้อ, ประวัติการจอง, ประวัติบริการ
- คะแนนสะสม/สิทธิพิเศษ (ถ้ามี Loyalty)

### 2.3 POS System
**ฟังก์ชันหลัก**
- เลือกสินค้า/บริการ, คิดเงิน, ออกใบเสร็จ
- วิธีชำระ: เงินสด/บัตร/QR
- จัดการสต็อกและแจ้งเตือนสินค้าใกล้หมด
- รายงานยอดขายรายวัน/รายสินค้า/รายช่องทาง
- ผูกลูกค้ากับสมาชิกอัตโนมัติ

### 2.4 After-Sales Service
**ฟังก์ชันหลัก**
- ลงทะเบียนสินค้า
- แจ้งซ่อม/เคลม + อัปโหลดหลักฐาน
- ติดตามสถานะงาน (Received → In Progress → Completed)
- ประวัติการซ่อมย้อนหลัง
- แจ้งเตือนสถานะผ่าน Line OA/อีเมล/SMS
- ให้ Chatbot ตอบสถานะงานจากเลข Ticket

### 2.5 Service Booking
**ฟังก์ชันหลัก**
- เลือกประเภทบริการ (ติดตั้ง/บำรุงรักษา/เทรนนิ่ง)
- เลือกวันเวลา (ดู Slot ว่าง)
- ยืนยันนัด + แจ้งเตือนล่วงหน้าอัตโนมัติ
- ลูกค้าสามารถเลื่อน/ยกเลิกนัดได้
- Staff Calendar สำหรับจัดคิวช่าง/ทีมบริการ

### 2.6 Line OA + Chatbot Integration
**ฟังก์ชันหลัก**
- Login ด้วย Line
- Sync โปรไฟล์พื้นฐานลูกค้า
- ส่ง Notification อัตโนมัติ (นัดหมาย/ซ่อม/โปรโมชัน)
- FAQ Bot + Intent routing ไปหาเจ้าหน้าที่
- เปิด Ticket ผ่าน Chatbot

### 2.7 Live Sales Summary
**ฟังก์ชันหลัก**
- เชื่อม Facebook Live / TikTok Live (ตาม API ที่รองรับ)
- ดึงคอมเมนต์คำสั่งซื้อ
- AI ช่วย parse คำสั่งซื้อและจับคู่ SKU
- Dashboard สรุปยอดแบบเรียลไทม์ (จำนวน/ยอดเงิน)
- สร้างออเดอร์เข้า POS อัตโนมัติ
- ส่งยืนยันออเดอร์ผ่าน Line OA

---

## 3) End-to-End Experience Map

1. ลูกค้าเห็นคอนเทนต์จากเว็บไซต์หรือโซเชียล → กด CTA เข้าระบบ
2. สมัครสมาชิก/ล็อกอิน (Line หรือช่องทางอื่น)
3. เลือกเส้นทาง:
   - ซื้อสินค้า/บริการ (POS/Checkout)
   - จองบริการ
   - แจ้งซ่อม/ติดตามงาน
4. ระบบแจ้งเตือนทุกเหตุการณ์สำคัญผ่าน Line OA
5. ลูกค้าติดตามสถานะได้จากหน้า Dashboard หรือ Chatbot
6. ผู้ดูแลวิเคราะห์ยอดขาย + SLA ผ่าน Admin Dashboard

---

## 4) Information Architecture (IA)

### Public Zone
- Home
- About
- Solutions
- Portfolio
- Blog/News
- Contact
- Login / Register

### Member Zone (Customer)
- Dashboard
- My Profile
- My Orders
- My Services (Ticket/Warranty)
- My Bookings
- Notifications
- Support Chat

### Staff Zone
- Service Queue Board
- Staff Calendar
- Ticket Management
- POS Console
- Live Order Console

### Admin Zone
- User & Role Management
- Product & Inventory
- Booking Rule / Time Slot Setup
- Chatbot Knowledge/FAQ Management
- Analytics & Reports
- Integration Settings (Line OA, Live channels, payment)

---

## 5) Suggested UX Flows

### Flow A: Request Demo (B2B Lead)
Home → Solution Detail → Request Demo Form → Thank You → CRM/Notification to Sales

### Flow B: Booking Service
Login → Select Service Type → Select Slot → Confirm Booking → Reminder via Line OA → Completed + Rating

### Flow C: After-sales Ticket
Login/Chatbot → Open Ticket → Attach Evidence → Track Status → Completed → CSAT Survey

### Flow D: Live Commerce to POS
Live Comment Capture → AI Parse Order → Operator Validate → Create POS Order → Payment Confirmation → Receipt + Line Message

---

## 6) Key Screens to Design (UI Scope)

1. Marketing Website
   - Home (hero + trust section + services + CTA)
   - Service Detail
   - Contact/Request Demo
2. Customer Portal
   - Dashboard summary card
   - Booking calendar + confirmation
   - Service ticket detail + timeline
3. Staff/Admin
   - POS screen
   - Service queue board (kanban-like)
   - Live order monitor
   - Analytics dashboard
4. Chatbot UX
   - FAQ quick reply
   - “เช็กสถานะงาน”
   - “เปิดเคสใหม่”

---

## 7) Design System Direction

### Visual Tone
- Brand personality: Professional + Innovative + Reliable
- Color roles:
  - Primary: ความน่าเชื่อถือ (น้ำเงิน/กรม)
  - Secondary: เทคโนโลยี (ฟ้า/ไซแอน)
  - Success/Warning/Error ที่มองเห็นชัด

### UI Rules
- ใช้ 8px spacing system
- ปุ่ม CTA ต้องมี Primary/Secondary/Tertiary ชัดเจน
- Form ต้องมี inline validation + helpful error message
- ทุกหน้าสำคัญต้องมี empty/loading/error state

### Accessibility
- Contrast ตาม WCAG AA
- รองรับ keyboard navigation สำหรับหน้าฟอร์มสำคัญ
- ฟอนต์ไทยอ่านง่าย (อย่างน้อย 16px ใน body บนมือถือ)

---

## 8) Data & Integration Architecture (High-level)

- **Identity Layer**: Membership + Role + Social/Line Login
- **Commerce Layer**: POS + Product + Inventory + Payment
- **Service Layer**: Booking + Ticket + SLA + Staff Calendar
- **Communication Layer**: Line OA + Chatbot + Email/SMS
- **Live Layer**: Live comment ingestion + AI parser + order mapper
- **Analytics Layer**: Sales/Service/Marketing dashboard

**Event-driven approach (แนะนำ)**
- ตัวอย่าง Event:
  - `booking.created`
  - `ticket.status_changed`
  - `order.paid`
  - `live.order_detected`
- Event เหล่านี้ trigger การแจ้งเตือนอัตโนมัติและอัปเดต Dashboard

---

## 9) MVP Roadmap (แนะนำ)

### Phase 1 (Launch 8-12 สัปดาห์)
- Corporate website + Contact/Request Demo
- Membership (basic) + Line Login
- POS (พื้นฐาน + รายงาน)
- Booking (พื้นฐาน)
- After-sales ticket + status tracking
- Line OA notification พื้นฐาน

### Phase 2
- Chatbot FAQ + ticket creation
- Staff advanced scheduling
- Loyalty / คะแนนสะสม
- Analytics dashboard ที่ลึกขึ้น

### Phase 3
- Live sales integration + AI order parser
- Auto mapping เข้า POS เต็มรูปแบบ
- Predictive analytics (ยอดขาย/ความหนาแน่นงานบริการ)

---

## 10) KPIs for UX/Product Success

- Conversion rate: Visitor → Lead (Request Demo)
- Activation rate: สมาชิกใหม่ที่ทำธุรกรรมแรกสำเร็จ
- Booking completion rate
- First response time / Ticket resolution time
- No-show rate ของงานนัดบริการ
- Live-to-order conversion rate
- NPS/CSAT หลังบริการ

---

## 11) Next Deliverables (ต่อยอดเป็นสเป็คได้ทันที)

1. Sitemap + User flow diagram
2. Low-fidelity wireframes (Web + Mobile)
3. UI Kit (tokens, components, form patterns)
4. Clickable prototype (Figma)
5. API contract draft สำหรับการเชื่อม POS/Booking/Line/Live
6. Tracking plan (GA4 + events + dashboard schema)

> หากต้องการ ผมสามารถแตกต่อเป็น “หน้าจอระดับ Wireframe รายหน้า” พร้อมลำดับ component และเนื้อหา (copy) ที่พร้อมส่งทีมออกแบบ/ทีมพัฒนาได้ทันที
