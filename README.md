# สร้าง QR code

เครื่องมือสร้าง QR code ฟรี ไม่มีลายน้ำ เปิดใช้ที่ https://natthaphonyay-hub.github.io/qr/

- ทำงานในเครื่องของผู้ใช้ทั้งหมด ข้อความที่พิมพ์ไม่ถูกส่งออก (หน้าเว็บตั้ง Content-Security-Policy ไม่ให้เชื่อมต่อที่ใด)
- QR แบบ static เก็บข้อความไว้ในรูปตรงๆ ไม่ผ่านเว็บใคร จึงไม่หมดอายุ
- ดาวน์โหลด PNG หรือ SVG ใส่โลโก้ตรงกลางและเปลี่ยนสีได้
- ไฟล์ `index.html` ไฟล์เดียว ดาวน์โหลดไปเปิดในเครื่องแบบไม่ต่อเน็ตก็ได้

## ที่มาของตัวสร้าง QR

ฝัง [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 โดย Kazuhiko Arase ใบอนุญาต MIT (ข้อความใบอนุญาตอยู่ใน `index.html`)

The word "QR Code" is registered trademark of DENSO WAVE INCORPORATED.
