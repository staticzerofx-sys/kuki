# NET SPEED — GitHub Pages only

เว็บทดสอบความเร็วแบบ Static ใช้ HTML/CSS/JavaScript ไม่มี Backend, VPS, Node.js หรือ API key ฝังในเว็บ

## ฟีเจอร์
- Download / Upload จากการรับส่งข้อมูลจริง
- HTTP latency และ jitter
- Speedometer และกราฟ
- Cloudflare Edge Anycast auto-routing
- ข้อมูล colo, IP, ISP เมื่อ API เปิดให้ใช้
- ประวัติผลทดสอบใน LocalStorage
- Dark/Light mode และ Responsive

## ติดตั้ง
1. สร้าง GitHub repository
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ไปที่ root
3. Settings → Pages
4. เลือก Deploy from a branch → `main` → `/ (root)` → Save

## ข้อจำกัดสำคัญ
Cloudflare Network Quality documentation ปัจจุบันระบุให้ส่ง authorization token ไปกับ measurement endpoints. Token ที่ต้องเก็บเป็นความลับไม่ควรฝังใน JavaScript สาธารณะของ GitHub Pages. โปรเจกต์นี้จึงไม่ฝัง token และจะรายงาน error หาก endpoint ปฏิเสธคำขอ (เช่น HTTP 401) แทนการแสดงตัวเลขปลอม

ต้องมีบริการทดสอบภายนอกที่อนุญาต CORS และ anonymous browser requests เพื่อให้ทดสอบได้จริงโดยไม่มี backend. นโยบายและการเข้าถึง endpoint อาจเปลี่ยนแปลงได้

Latency เป็น HTTP round-trip ไม่ใช่ ICMP ping. Jitter คือค่าเฉลี่ยความต่างระหว่าง latency ที่วัดต่อเนื่อง. Packet loss ไม่ได้วัด เพราะต้องใช้ UDP/WebRTC TURN และ credentials. ผลเป็นเส้นทางระหว่าง browser กับ Cloudflare edge และการทดสอบใช้ดาต้าจำนวนมากได้.

อ้างอิง:
- https://developers.cloudflare.com/network-quality/reference/measurement-endpoints/
- https://github.com/cloudflare/speedtest
