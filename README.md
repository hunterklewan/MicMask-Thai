# MicMask TH — เวอร์ชันภาษาไทย

**แอปเปลี่ยนเสียง AI แบบเรียลไทม์บน Android ที่ประมวลผลในเครื่อง**

> โครงการนี้เป็น **fork แปลภาษาไทยอย่างไม่เป็นทางการ** ของ
> [Taocrypt/MicMask](https://github.com/Taocrypt/MicMask)
> โดยอ้างอิงซอร์สต้นฉบับเวอร์ชัน **2.1.0** (commit `e1fdaba`)
> และเผยแพร่ภายใต้สัญญาอนุญาต **GPL-3.0** เช่นเดียวกับต้นฉบับ
>
> ต้นฉบับ: <https://github.com/Taocrypt/MicMask> ·
> คู่มือต้นฉบับ: [docs/manual.zh-CN.md](docs/manual.zh-CN.md) ·
> ประวัติเวอร์ชัน: [CHANGELOG.md](CHANGELOG.md)
>
> ชื่อและไอคอนแตกต่างจากต้นฉบับเพื่อไม่ให้สับสนกับเวอร์ชันทางการ
> โครงการนี้ไม่มีความเกี่ยวข้องกับ Taocrypt หรือผู้พัฒนา MicMask

MicMask แปลงเสียงของคุณเป็นอีกโทนแบบเรียลไทม์บนโทรศัพท์ แล้วส่งเสียงที่แปลงแล้วเข้าไมโครโฟนของ QQ, WeChat, เกม และแอปอื่น ๆ โดยไม่ต้อง Root และไม่อัปโหลดเสียงขึ้นเซิร์ฟเวอร์

## ทำไมต้อง MicMask

- **ไม่ต้อง Root** — ใช้ [Shizuku](https://shizuku.rikka.app/) เพื่อส่งเสียงในนาม shell
- **ไม่ต้องใช้เครื่องเสมือนหรือแอปแยก** — เปิดแอปเป้าหมายตามปกติ
- **AI ประมวลผลในเครื่องจริง** — ใช้ RVC กับ ONNX Runtime บน CPU ของโทรศัพท์
- ** latency ต่ำ** — ประมาณ 300 ms จากต้นทางถึงปลายทาง (วัดบน Snapdragon 8 Gen 3 โหมดมาตรฐาน)
- **ฟรีและโอเพนซอร์ส** — GPL-3.0 ไม่มี subscription ไม่มี in-app purchase

## ฟีเจอร์

- **AI เปลี่ยนเสียงเรียลไทม์** — โหมดมาตรฐาน 0.3 วินาที / ประหยัดพลังงาน 0.5 วินาที, เลือกอัตโนมัติตามความเร็วเครื่อง, ลดระดับอัตโนมัติเมื่อตามไม่ทัน; ปรับ pitch ครึ่งเสียง, สัดส่วน index, เกณฑ์ตัดเสียงเงียบ, จำนวน thread และการผูก inference กับ big core; สลับเสียงระหว่างเปลี่ยนเสียงได้
- **เร่งความเร็ว inference (ตั้งแต่ 2.1)** — vocoder เลือก ORT / NEON fp16 / Snapdragon NPU; HuBERT ใช้ NPU ได้; ไลบรารี NPU จะดาวน์โหลดจาก Maven ทางการหลังผู้ใช้ยินยอม และไม่แจกมากับ APK
- **ทดสอบประสิทธิภาพในคลิกเดียว** — วัดเครื่องจริงแล้วเลือก vocoder, backend ของ HuBERT และจำนวน thread ที่เร็วที่สุดให้อัตโนมัติ
- **ปรับเสียงละเอียด (ทดลอง)** — loudness follow, formant shift และ phase lock
- **นำเข้าเสียง** — ดาวน์โหลดจากคลังโมเดลชุมชน หรือนำเข้า `.pth` + `.index` ของ RVC บนโทรศัพท์ (แปลงและ quantize ในเครื่อง); รองรับ ONNX ที่ export จาก w-okada
- **ขอบเขตการทำงาน** — ตรวจจับแอปที่กำลังบันทึกเสียงอัตโนมัติ หรือเลือกแอปเป้าหมายเอง
- **เปลี่ยนเสียงแบบธรรมดา** — pitch shift + effect ความหน่วงต่ำ พร้อม preset ชาย→หญิง, โลลิ, พี่สาว, ลุง, หุ่นยนต์ และแชร์ preset ด้วยรหัส
- **การ์ดเสียงเสมือน** — preset ฉาก, มิติเสียง, ไดนามิก และ EQ
- **ส่งเสียงเอฟเฟกต์เข้าไมค์** — เสียง CC0 ในตัว รองรับสร้าง/นำเข้า/แชร์แพ็ก `.mim3`
- **แปลงเสียงจากไฟล์** — แปลงทั้งไฟล์คุณภาพสูง แบ่งไฟล์ยาวอัตโนมัติ export หรือส่งเข้าไมค์ได้
- **ข้อความเป็นเสียง** — สังเคราะห์เสียงภาษาจีนในเครื่องด้วย GPT-SoVITS
- **หน้าต่างลอย** — สลับโหมด/preset และดูประสิทธิภาพขณะเล่นเกมหรือแชท
- **โหมดปกติ** — ใช้ลำโพงเมื่อไม่มี Shizuku
- **อัปเดตในแอป** — รองรับ GitHub Releases และเลือก mirror ดาวน์โหลด
- **คู่มือในแอป** — ตั้งค่า → อื่น ๆ → คู่มือการใช้งาน

## ภาพหน้าจอ

<p align="center">
<img src="docs/screenshots/store/01.png" width="30%"> <img src="docs/screenshots/store/02.png" width="30%"> <img src="docs/screenshots/store/03.png" width="30%">
<img src="docs/screenshots/store/04.png" width="30%"> <img src="docs/screenshots/store/05.png" width="30%"> <img src="docs/screenshots/store/06.png" width="30%">
</p>

ภาพโปรโมตสร้างโดย [NimoteShot](https://github.com/mobiledevloperlab/nimoteshot) จากภาพหน้าจอจริงของต้นฉบับ (`docs/screenshots/01–06.png`) ภาพอาจแสดง UI ภาษาจีน/อังกฤษเพราะเป็นภาพจาก upstream

## ดาวน์โหลด

APK ทางการของต้นฉบับ: [Taocrypt/MicMask Releases](https://github.com/Taocrypt/MicMask/releases/latest) — ชื่อไฟล์ `MicMask-<version>-android-arm64-v8a.apk`

> Repo นี้เป็นซอร์สเวอร์ชันแปลไทย ยังไม่มี APK ที่ build และลงนามโดยผู้ดูแล repo นี้
> หาก build เอง กรุณาอ่าน[คู่มือภาษาไทย](docs/manual.th.md)และตรวจสอบว่าลงนามด้วยคีย์ของคุณเอง
>
> แพ็กเกจยังใช้ `com.taocrypt.micmask` เหมือนต้นฉบับ แต่ APK ที่ build เองจะใช้คีย์คนละตัว
> จึงติดตั้งทับ official ไม่ได้ หากติดตั้ง official อยู่ต้องถอนก่อน (ข้อมูลในแอปจะหาย)
> และไม่สามารถติดตั้งควบคู่กับ official ได้

## เริ่มใช้งานอย่างเร็ว

1. **ติดตั้ง MicMask TH** แล้วอ่านและยอมรับข้อกำหนดการใช้งาน อนุญาตไมโครโฟน
2. **ติดตั้งและเปิด Shizuku** (Android 11 ขึ้นไปใช้ Wireless debugging ได้ ไม่ต้องต่อคอมพิวเตอร์) แล้วไปที่ **ตั้งค่า → โหมดการทำงาน → โหมด Shizuku** เพื่ออนุญาต
3. **เพิ่มเสียง** — ไปที่ **ตั้งค่า → คลังโมเดล** เพิ่มคลังที่เชื่อถือได้ แล้วดาวน์โหลดเสียง หรือไปที่ **เปลี่ยนเสียง → AI เปลี่ยนเสียง → นำเข้าโมเดล** เพื่อนำเข้า `.pth` + `.index`
4. **เริ่มเปลี่ยนเสียง** — เลือกเสียง ปรับ pitch (ชาย→หญิง +12) แล้วกด **เริ่ม**
5. **เปิด QQ / WeChat / เกม** แล้วใช้เสียงตามปกติ; ใส่หูฟังและเปิด **monitor** เพื่อฟังเสียงตัวเอง

ขั้นตอนละเอียดและวิธีแก้ปัญหาอยู่ใน **[คู่มือภาษาไทย](docs/manual.th.md)**

## ความต้องการของระบบ

| รายการ | ข้อกำหนด |
| --- | --- |
| Android | 8.0 ขึ้นไป; โหมด Shizuku ต้องใช้ Android 10 ขึ้นไป |
| สถาปัตยกรรม | arm64-v8a เท่านั้น |
| CPU | อ้างอิง Snapdragon 8 Gen 3; ชิปกลางแนะนำโหมดประหยัด 0.5 วินาที; Snapdragon รองรับ NPU |
| อื่น ๆ | โหมดเรียลไทม์ต้องใช้ Shizuku; แนะนำใส่หูฟัง |

## ข้อจำกัดที่ทราบ

- latency ประมาณ 300 ms วัดบน Snapdragon 8 Gen 3 โหมดมาตรฐาน เครื่องอื่นอาจช้ากว่าและจะลดเป็นโหมดประหยัดอัตโนมัติ
- โมเดล quantize มีการสูญเสียคุณภาพเสียงเมื่อเทียบกับเวอร์ชันบนคอมพิวเตอร์
- การใช้ลำโพงอาจเกิดเสียงหวีด ให้ใส่หูฟัง
- บางรุ่น/บางระบบไม่อนุญาตให้ส่งเสียงเข้าไมค์; ใช้โหมดปกติอัดเล่นได้
- โหมดปกติออกเสียงทางลำโพง อีกฝ่ายอาจได้ยินเสียงจริงพร้อมกัน
- Shizuku ที่เปิดผ่าน Wireless debugging ต้องเปิดใหม่หลังรีบูต

## โมเดลและลิขสิทธิ์เสียง

Repo นี้ **ไม่มีโมเดลเสียงใด ๆ** ทั้งสิ้น ต้นฉบับก็ไม่มีเช่นกัน ผู้ใช้ต้องดาวน์โหลดหรือนำเข้าโมเดลเอง และต้องมีสิทธิ์ในเสียงนั้น ๆ

- ใช้เสียงของคุณเอง หรือเสียงที่ได้รับอนุญาตจากเจ้าของสิทธิ์เท่านั้น
- การใช้เสียงบุคคลจริง (นักแสดง, คนดัง, คนใกล้ตัว) อาจละเมิดสิทธิ์ในเสียง บุคลิก และภาพลักษณ์
- การใช้เสียงตัวละครอนิเมะ/เกมอาจเกี่ยวข้องกับนักพากย์และเจ้าของลิขสิทธิ์
- เนื้อหาสังเคราะห์ที่กฎหมายกำหนดให้ติดป้าย ต้องติดป้ายตามข้อกำหนด

## NPU และการเร่งความเร็ว

ตั้งแต่ MicMask 2.1 AI เรียลไทม์สามารถใช้ NPU ของ Snapdragon (QNN HTP) ได้:

- **Vocoder** — อัตโนมัติ / ORT / NEON fp16 / NPU; อัตโนมัติจะวัดและเลือกวิธีที่เร็วที่สุด; NEON fp16 ต้องใช้คำสั่ง ARMv8.2 half-precision
- **HuBERT บน NPU** — สวิตช์แยก; ครั้งแรกจะแก้และ compile โมเดลในเครื่อง ถ้าไม่เร็วกว่า CPU หรือตรวจสอบไม่ผ่านจะกลับไปใช้ CPU
- **ส่วนประกอบ NPU** — QNN runtime เผยแพร่ภายใต้สัญญาของ Qualcomm ไม่ใช่ส่วนหนึ่งของ MicMask โอเพนซอร์ส และไม่แจกมากับ APK/repo; ครั้งแรกที่เปิดจะขอความยินยอมแล้วดาวน์โหลดจาก Maven Central หรือ mirror ในประเทศ พร้อมตรวจสอบทีละไฟล์
- รองรับ Snapdragon ตาม SoC และเลือก HTP version อัตโนมัติ (V68–V81) ชิป MediaTek ใช้ CPU เท่านั้น
- หากเกิดข้อผิดพลาดหรือตรวจสอบไม่ผ่าน ระบบจะกลับไปใช้ CPU โดยไม่กระทบเสียง

ข้อมูลทดสอบของแต่ละเครื่องและสคริปต์แปลงอยู่ใน [qnntest/results](qnntest/results/README.md) ตัวเลข latency อ้างอิงยังใช้ “Snapdragon 8 Gen 3 โหมดมาตรฐานประมาณ 300 ms”

## Build จากซอร์ส

```sh
./gradlew :app:assembleDebug
```

ต้องใช้ JDK 17 และ Android SDK (compileSdk 37) การ build แบบ release ใช้ `-PsigningProps=signing.properties` (storeFile / storePassword / keyAlias / keyPassword) และ **ห้าม commit ไฟล์ลงนาม/keystore ลง repo**

เมื่อ push tag `v<version>` GitHub Actions จะ build และสร้าง Release โดยใช้ข้อความจาก [CHANGELOG.md](CHANGELOG.md) คู่มือในแอปสร้างจาก `docs/manual.th.md` ผ่าน `copyManual` ใน `app/build.gradle.kts`

## เครดิตและที่มา

โครงการนี้แปลและดัดแปลงจาก:

- **[Taocrypt/MicMask](https://github.com/Taocrypt/MicMask)** — ต้นฉบับ, GPL-3.0, commit `e1fdaba`, เวอร์ชัน 2.1.0
- [atri-vc](https://github.com/spider996/atri-vc) — จุดเริ่มต้นของ RVC บน Android
- [RVC-Android](https://github.com/ouor/RVC-Android) — แนวทาง inference RVC บน Android
- [mobile-rvc](https://github.com/nasuiyile/mobile-rvc) — อ้างอิงเรียลไทม์บนมือถือ; native NEON fp16 vocoder, loudness follow, formant shift และ phase lock (MIT)
- [RVC WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) — Retrieval-based Voice Conversion
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) — ข้อความเป็นเสียง
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) — inference engine
- [Shizuku](https://github.com/RikkaApps/Shizuku) — สิทธิ์ shell โดยไม่ต้อง Root
- [Miuix](https://github.com/compose-miuix-ui/miuix) — UI components
- TorchGate / noisereduce — แนวทางลดเสียงรบกวน (MIT)

รายละเอียดใบอนุญาตของต้นฉบับและบุคคลที่สามทั้งหมดอยู่ใน [NOTICE.md](NOTICE.md) และ [LICENSE](LICENSE)
รายละเอียดการแปลและรายการไฟล์ที่แก้อยู่ใน [docs/TRANSLATION.md](docs/TRANSLATION.md)

## ข้อจำกัดความรับผิด

- โครงการนี้มีไว้เพื่อการเรียนรู้และความบันเทิงเท่านั้น **ห้ามใช้ปลอมตัว แอบอ้าง หลอกลวง คุกคาม หรือผิดกฎหมาย** ผู้ใช้รับผิดชอบเองทั้งหมด
- ต้องได้รับอนุญาตจากเจ้าของเสียงก่อนใช้โมเดลเสียงของผู้อื่น
- ข้อความนี้ไม่ใช่คำแนะนำทางกฎหมาย

## สัญญาอนุญาต

[GPL-3.0](LICENSE) — ต้องคงข้อความลิขสิทธิ์และเปิดเผยซอร์สเมื่อแจกจ่ายเวอร์ชันดัดแปลง

ประกาศ/ตำแหน่งแนะนำ/feedback/สถิติไม่ระบุตัวตนใช้ Beacon SDK (MIT, ดู [beacon/LICENSE](beacon/LICENSE)); ถ้า build ในเครื่องโดยไม่ใส่ backend URL ระบบจะปิดการใช้งานเอง
