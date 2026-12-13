# Asterisk / FreePBX Thai Sound Pack (th)

ชุดไฟล์เสียงระบบภาษาไทยสำหรับ Asterisk, FreePBX และ Issabel

## 1. รายละเอียดแพ็กเกจ (Package Contents)
- ฟอร์แมตเสียง: ครบทั้ง 4 โคเดก (.wav, .ulaw, .alaw, .g722) ในโฟลเดอร์ th/ (ตัดโฟลเดอร์ custom ออกแล้ว)
- ไฟล์อ้างอิง: แนบไฟล์ต้นฉบับคำแปลและไวยากรณ์ core-sounds-th.txt และ extra-sounds-th.txt สำหรับนำไปศึกษาหรือพัฒนาต่อ

## 2. ดาวน์โหลด (Download)
ดาวน์โหลดไฟล์ asterisk-freepbx-thai-sounds-th.tar.gz ได้ที่หน้า Releases (v1.0.0):
https://github.com/thanamat/asterisk-freepbx-thai-sounds/releases/tag/v1.0.0

## 3. วิธีติดตั้งบนเซิร์ฟเวอร์ (Installation)

### ขั้นที่ 1: แตกไฟล์เข้าโฟลเดอร์เสียงของระบบ
tar -xzvf asterisk-freepbx-thai-sounds-th.tar.gz -C /var/lib/asterisk/sounds/

### ขั้นที่ 2: ตั้งค่าเจ้าของไฟล์และสิทธิ์ (Permissions)
chown -R asterisk:asterisk /var/lib/asterisk/sounds/th
find /var/lib/asterisk/sounds/th -type d -exec chmod 755 {} \;
find /var/lib/asterisk/sounds/th -type f -exec chmod 644 {} \;

### ขั้นที่ 3: เปิดใช้งานบนหน้าเว็บ FreePBX
1. เข้าเมนู Admin > Sound Languages
2. เลือกตั้งค่าภาษาเป็น th
3. กดปุ่ม Apply Config มุมขวาบน
