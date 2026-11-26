# แหล่งที่มาและการแปลภาษาไทย

## ต้นฉบับ

| รายการ | ข้อมูล |
| --- | --- |
| โครงการ | [Taocrypt/MicMask](https://github.com/Taocrypt/MicMask) |
| เวอร์ชันที่ใช้แปล | 2.1.0 |
| Commit ต้นทาง | `e1fdaba` |
| สัญญาอนุญาต | GPL-3.0 |
| ภาษาต้นฉบับ | จีนตัวย่อ (มี `assets/i18n/en.json` สำหรับอังกฤษ) |
| เว็บไซต์ | <https://micmask.taocrypt.com/> |

## สิ่งที่แปล/แก้ไขใน repo นี้

- `app/src/main/assets/i18n/th.json` — คำแปล UI ภาษาไทย ครบทุก key ของ `en.json`
- `app/src/main/kotlin/com/taocrypt/micmask/I18n.kt` — เพิ่มภาษาไทย (รหัส 3), ตรวจจับระบบ `th`, fallback เป็นอังกฤษ
- `app/src/main/kotlin/com/taocrypt/micmask/ui2/V2App.kt` — เพิ่มตัวเลือก “ไทย” ในหน้าภาษา
- `app/src/main/res/values-th/strings.xml` — ชื่อแอป/ข้อความแชร์/คำอธิบาย QQ
- `README.md` — README ภาษาไทย
- `docs/manual.th.md` — คู่มือภาษาไทย
- `app/build.gradle.kts` — ใช้ `docs/manual.th.md` เป็นคู่มือในแอป
- `ManualPage.kt`, `AboutPage.kt`, `Updater.kt` — ชี้ลิงก์/อัปเดตมาที่ repo นี้

## สิ่งที่ไม่ได้แก้

- โค้ดประมวลผลเสียง, โมเดล, native vocoder และ dependency ทั้งหมดยังเหมือนต้นฉบับ
- `README.zh-CN.md` และ `docs/manual.zh-CN.md` เก็บต้นฉบับจีนไว้เพื่อตรวจเทียบ
- `LICENSE`, `NOTICE.md` และประกาศบุคคลที่สามคงไว้ครบถ้วน

## ข้อความที่ต้องคงไว้

MicMask ต้นฉบับเป็น GPL-3.0 และมีข้อกำหนดให้เวอร์ชันดัดแปลงใช้ชื่อ/ไอคอนต่างจากต้นฉบับ ชื่อ **MicMask TH** และไอคอนใหม่ใน repo นี้จึงใช้แยกจากเวอร์ชันทางการ

## เครดิตบุคคลที่สาม

ดูรายการเต็มใน [NOTICE.md](../NOTICE.md) และไฟล์ใน `notices/` โดยเฉพาะ:

- atri-vc (MIT)
- mobile-rvc (MIT)
- RVC WebUI (MIT)
- GPT-SoVITS
- ONNX Runtime
- Shizuku
- Miuix
- TorchGate / noisereduce (MIT)
- liquid-glass (MIT)

## ข้อจำกัด

Repo นี้ไม่มีโมเดลเสียงและไม่มี APK ที่ลงนามโดยผู้ดูแล การ build/แจกจ่ายต้องปฏิบัติตาม GPL-3.0 และตรวจสอบสิทธิ์ของโมเดลเสียงที่ผู้ใช้เพิ่มเอง
