# PEAK Open API: HTTP headers สำหรับยืนยันตัวตน

สรุปจากเอกสารสาธารณะของ PEAK (developers.peakaccount.com) ค้นเมื่อ 2026-11-30
ไฟล์นี้ไม่มีค่า secret ใด ๆ

- Production: `https://api.peakaccount.com`
- UAT: `https://peakengineapidev.azurewebsites.net`

## Header ที่ต้องส่งกับ endpoint ทั่วไป (เช่น `GET /api/v1/Products`)

เอกสารระบุเป็น required ทั้ง 4 ตัว (ชนิด string) และไม่มี security scheme แยก

| Header           | ความหมาย                                                                                                      | สถานะ                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `Time-Stamp`     | เวลารูปแบบ `yyyyMMddHHmmss` ต้องเป็น UTC+0 (ตัวอย่าง `20160830072630`)                                        | ยืนยันแล้ว                                                                    |
| `Time-Signature` | HMAC-SHA1 ของค่า Time-Stamp โดยใช้ `connectId` เป็น secret key                                                 | เอกสารระบุอัลกอริทึม HMAC-SHA1 และ key = `connectId` (หน้า Products และ guide) · **ยังไม่ยืนยัน**: ว่า `connectId` ที่ใช้เป็น key ตรงกับค่าที่ส่งใน body จริงหรือไม่ (ชื่อค่าลับคู่กันยังขัดกัน) และรูปแบบเข้ารหัสผลลัพธ์ (hex หรือ base64) เอกสารไม่ระบุ — ให้ทดสอบใน UAT |
| `Client-Token`   | token ระบุ client ต่อ PEAK ได้จาก `POST /api/v1/ClientToken` อายุ 24 ชั่วโมง                                   | ยืนยันแล้ว                                                                    |
| `User-Token`     | token ที่ PEAK สร้างให้ ระบุธุรกิจและผู้ใช้ PEAK                                                               | ยืนยันแล้ว (วิธีได้มา) · **ยังไม่ยืนยัน**: อายุของ token เอกสารไม่ระบุ        |

## การขอ Client Token (`POST /api/v1/ClientToken`)

- ส่ง header `Time-Stamp`, `Time-Signature`, `Content-Type: application/json` (ไม่ต้องมี `Client-Token` / `User-Token`)
- body ใช้ `connectId` คู่กับค่าลับที่ PEAK ส่งทางอีเมล — **ยังไม่ยืนยัน**: ชื่อ field ของค่าลับ (`connectKey` ตามหน้า OpenAPI reference หรือ `password` ตาม guide) และชื่อ field ผลลัพธ์ (`PeakClientToken.token` หรือ `peakClientToken.token`) เอกสารสองหน้าขัดกัน (ดูหัวข้อด้านล่าง) · resCode 200 "Token Authorized"
- จำกัด 10 requests ต่อนาที
- Application Code ไม่ใช่ค่าที่ใช้ยิง endpoint นี้โดยตรง
- 1 Client Token ใช้ได้กับทุกธุรกิจของ Client User คนเดียว
- แนวทางที่เอกสารแนะนำ: ขอครั้งเดียวแล้วใช้ซ้ำ, ขอใหม่เมื่อใกล้หมดอายุหรือเมื่อได้ auth error, ไม่ขอใหม่ทุกครั้งที่เรียก API, เก็บ token ฝั่ง backend

## การได้ User Token

1. Client User สร้าง Application Code ให้ผู้ใช้ธุรกิจ
2. ผู้ใช้กรอกในหน้าตั้งค่าเชื่อมต่อแอปพลิเคชันภายนอกใน PEAK
3. กดยืนยันยอมรับการเชื่อมต่อ
4. ระบบ PEAK สร้าง User Token อัตโนมัติ (Client User หนึ่งรายมีได้หลาย User Token)

## ข้อที่ยังไม่ยืนยัน / ขัดกันในเอกสาร

- รูปแบบเข้ารหัสผลลัพธ์ของ `Time-Signature` (hex หรือ base64) ไม่ระบุ — ให้ทดสอบใน UAT
- อายุและการหมดอายุของ `User-Token` ไม่ระบุ
- ชื่อ field ใน body ของ Create Client Token ขัดกันระหว่างหน้า OpenAPI reference (`connectId` / `connectKey`, ผลลัพธ์ `PeakClientToken`) กับ guide (`connectId` / `password`, `peakClientToken`) — ยังไม่ทราบว่าอันไหนถูก ให้ทดสอบใน UAT
- รูปแบบค่าของ `Client-Token` / `User-Token` นอกจากตัวอย่าง GUID ของ Client Token ไม่มีข้อกำหนดเพิ่ม
- ไม่ได้เปิดอ่านหน้า FAQ/troubleshooting, changelog และ llms.txt ของเว็บ PEAK และไม่นับแหล่งบุคคลที่สาม

## แหล่งอ้างอิง

- <https://developers.peakaccount.com/reference/get_api-v1-products>
- <https://developers.peakaccount.com/reference/post_api-v1-clienttoken>
- <https://developers.peakaccount.com/reference/peak-api-client-token-guide.md>
- <https://developers.peakaccount.com/reference/peak-api-user-token-guide.md>
