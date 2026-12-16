# Lot Withdraw Improve — MH × EWB (Wafer Sort CSP)

> **EN summary.** Material handlers (MH) on a wafer sort CSP floor spend 90+ min per round deciding which lots to withdraw for the testers.
> One button (GENERATE) reads the planner board (EWB) and builds a 24 h withdrawal list in 4 bands of 6 h.
> Back-test on 16 days: 795/795 run-outs in the first band were flagged MUST, 0 late. Decision time per round 90+ → 0 min.
> **The only input it really needs: hours of work left per tester.** Data in this repo is anonymised.

---

## 1. ปัญหา
- MH (3 คน/กะ) ต้องเบิกล็อตจาก die bank ให้ tester ไม่ว่าง
- การตัดสินใจว่าจะเบิกล็อตไหน ใช้ **90+ นาที/รอบ** (ไล่ดู 80+ tester บน EWB, บวกชั่วโมง REM ด้วยตา, เช็คกับระบบอื่น)
- กฎ **"+6"** อยู่ในความจำ ("เบิกถ้า tester จะหมดงานก่อน 01:00") — เขียนเป็นกฎแล้วตรงกับที่ MH เบิกจริงแค่ **46/75 ล็อต (61%)**; จริงๆ MH ดูล่วงหน้าประมาณ 1 วัน
- die bank ใช้เวลา **1.3–2 ชม.** กว่าล็อตจะมาถึง → ต้องตัดสินใจล่วงหน้า

## 2. ไอเดีย — ต้องการข้อมูลแค่ตัวเดียว
**ชั่วโมงงานที่เหลือของแต่ละ tester** = REM ของล็อตที่กำลังรัน + ล็อตที่เบิกมารอหน้าเครื่องแล้ว

ถ้าระบบ (EWB ใหม่ / IT) ให้ตัวเลขนี้ได้ → สร้างลิสต์ได้ทันที ไม่ขึ้นกับหน้าตาเว็บ EWB
(ตอนนี้ demo อ่านจากข้อความที่ copy มาจากหน้า EWB — ดู [docs/01-process-flow.md](docs/01-process-flow.md#4-ewb-อ่านยังไง))

## 3. กฎ — กด GENERATE → ลิสต์ 24 ชม. แบ่ง 4 ช่วง × 6 ชม.
| ช่วง (กดตอน 07:00) | ความหมาย |
|---|---|
| **07–13 MUST (แดง)** | ชั่วโมงที่เหลือ **< 8** (6 ชม. ของช่วง + 2 ชม. die bank) → ต้องเบิกเลย |
| 13–19 | เบิกล่วงหน้าได้ |
| 19–01 | เบิกล่วงหน้าได้ |
| 01–07 | เบิกล่วงหน้าได้ |

- เวลาเริ่มรอบล็อกไว้ที่ 07 / 13 / 19 / 01 — เช่นกดตอน 07:22 → นับจาก 07:00; กดตอน 14:32 → นับจาก 13:00 (กดก่อนรอบได้ไม่เกิน 1 ชม. = นับเป็นรอบถัดไป)
- tester ละ 1 ล็อตใหม่ต่อการกด 1 ครั้ง
- ข้าม: tester ไม่ Active, ล็อต HOLD / RETURN TO DB / จบแล้ว
- ล็อตที่รันอยู่ไม่มีเลข REM → **เทา** ให้ MH เช็คเอง
- มาตรฐาน: **2 รอบ/วัน (07:00, 19:00)** เบิกแดง + 2 ช่วงถัดไป = ล็อตเดียวกับ "+6" → WIP ไม่มากกว่าเดิม
- ขั้นต่อไป (ยังไม่ได้ทำ): 4 รอบ/วัน เบิกแค่ MUST → WIP น้อยลง แต่ die bank ต้องส่งได้ใน ≤ 2 ชม. ทุกรอบ

ขั้นตอนเต็ม 8 ข้อ: [docs/03-ewb-accuracy-backtest.md](docs/03-ewb-accuracy-backtest.md#3-โปรแกรมทำอะไร-ต่อ-1-tester)

## 4. ผลลัพธ์ (back-test 1,567 checks, 88 lots, 19 testers, 16 วัน)
| เรื่อง | ผล |
|---|---|
| tester ที่หมดงานช่วง 07–13 ถูกจัดเป็น MUST | **795 / 795** |
| tester ที่หมดงานก่อน 01:00 อยู่ในลิสต์ | **1,318 / 1,318** |
| บอกช้าเกินไป (tester ต้องรอ) | **0** |
| จบในช่วงที่ลิสต์บอกจริง | 07–13 **100%** · 13–19 **95%** · 19–01 **70%** · 01–07 **64%** |
| เวลาตัดสินใจ | 90+ → **0 นาที/รอบ** = **180 นาที/วัน** (2 รอบ) |
| เวลาที่ได้คืน | 180 ÷ 62.9 = **2.86 ล็อต/วัน** ≈ รองรับ **+16 tester** (241 → 257) ≈ 0.82 MH (ไม่ใช่ลดคน) |

ช่วงไกล % ต่ำลง เพราะยิ่งไกลยิ่งทายยาก → แก้ด้วยการกดบ่อยขึ้น จะได้ข้อมูลใหม่ทุกครั้ง

## 5. ในนี้มีอะไร
| Path | คืออะไร |
|---|---|
| [docs/01-process-flow.md](docs/01-process-flow.md) | flow งาน MH ทีละขั้น, ใครทำอะไร, EWB อ่านยังไง, กฎ "+6" |
| [docs/02-time-study.md](docs/02-time-study.md) | จับเวลา: งานต่อ 1 ล็อต 62.9 นาที, 1 กะ 1,800 นาที แยก VA/NNVA/NVA, Pareto |
| [docs/03-ewb-accuracy-backtest.md](docs/03-ewb-accuracy-backtest.md) | EWB แม่นแค่ไหน, back-test, ผลลัพธ์, WIP trade-off, control plan |
| `time-study/MH-Time-Study.xlsx` | ไฟล์จับเวลา (Timing x30, Ticket Log; มี sheet ซ่อน: MH, Work Sampling, Control Chart, Pareto NVA, C2F → Unhide) |
| `time-study/MH-Space-Capacity-Study.xlsx` | template สำหรับศึกษาพื้นที่ rack/N2 cabinet และงาน MH (ยังว่างเป็นส่วนใหญ่) |
| `web-demo/ewb-list-24h.html` | หน้า EWB จำลอง + ปุ่ม GENERATE |
| `web-demo/rule.js` | กฎทั้งหมด (`decide()`) — ใช้ได้ทั้ง browser และ Node |
| `web-demo/rule.test.js` | 23 tests |
| `web-demo/import.js` | แปลงข้อความที่ copy จากหน้า EWB → JSON snapshot |
| `web-demo/change-pairs.js`, `*.json` | snapshot EWB 14 ชุด (anonymised) |

## 6. วิธีรัน
```powershell
# เปิด demo (Edge / Chrome) — ไม่ต้องมี server
start web-demo\ewb-list-24h.html          # กด GENERATE 24 h LIST
# เปิดลิสต์ทันที: ต่อท้าย URL ด้วย ?gen=1 ; เลือก snapshot ได้ที่กล่อง DEMO ONLY ซ้ายล่าง

# tests (Node 18+)
cd web-demo
node --test rule.test.js                  # ต้องได้ pass 23, fail 0

# เพิ่ม snapshot ใหม่จากหน้า EWB (copy ทั้งหน้า → paste.txt)
node import.js paste.txt --at 2026-11-10T07:22
```

## 7. สิ่งที่ต้องทำต่อ (handover to-do)
1. **IT: ให้เลขชั่วโมงที่เหลือต่อ tester** (หรือ REM ต่อล็อต + location) จากระบบโดยตรง → ส่งเข้า `decide()` ใน `rule.js` แทนการ copy หน้า EWB. รูปแบบข้อมูลที่ต้องการ: ดู [data contract](docs/01-process-flow.md#5-data-contract--ข้อมูลที่โปรแกรมต้องการ)
2. **Bug:** `ewb-list-24h.html` บรรทัด `sinceDay0` ใช้ `d > 24 - EARLY_H` ควรเป็น `>=` — กดตรง 06:00 / 12:00 / 18:00 / 00:00 พอดี จะได้ลิสต์แค่ 1 ชม.
3. **ล็อตเทา (ไม่มี REM):** ขอให้ระบบมี REM ทุกล็อตที่รันอยู่ จะได้ไม่ต้องเช็คมือ
4. **Control รายสัปดาห์ (2 ตัว):**
   - WIP รอ = เวลาเริ่มบน tester (tester log) − เวลาล็อตพร้อม (ลิสต์ + die bank) → ค่าเฉลี่ยไม่เกินเดิม (อ้างอิง 7.7 ชม./ล็อต)
   - ความแม่น EWB = tester ที่หมดงาน 07–13 ที่เป็นแดง ÷ ทั้งหมดที่หมดงาน 07–13 (อ้างอิง 795/795)
5. **นับล็อตที่ถูกแทรกหลังกด** (insert) ทุกสัปดาห์ — ยังไม่มีตัวเลข `?????`
6. **ถ้าจะไป 4 รอบ/วัน:** จับเวลารอบที่เพิ่ม `?????`, ยืนยัน die bank ≤ 2 ชม. ทุกรอบ `?????`, เคลียร์กับ cut-off 11:00 ของกะเช้า
7. **จับเวลาซ้ำ** ขั้นที่มีค่าเดียว: print setup sheet, create ink map, เดินต่อเที่ยว (กี่ล็อตต่อเที่ยว `?????`), Ricmar load/unload, Ricmar ขากลับเกิดบ่อยแค่ไหน `?????`
8. **งานถัดไปที่ใหญ่สุด:** Check Map = 49% ของเวลา MH (เช็ค 3 ระบบ copy ไม่ได้) — ควรทำเป็นโปรเจกต์ระบบแยก

## 8. ข้อมูลใน repo นี้ถูกทำให้เป็นนิรนาม
- ชื่อ tester / lot / device → `DOT-001`, `LOT-0001`, `DEVICE-001` (prefix ตระกูล tester คงไว้)
- ชื่อคน / รหัสพนักงานในช่อง Location → `PERSON`; รหัส site → `SITE-A…D`; prober / asset ID ลบออก
- comment เหลือแค่ที่กฎใช้ (`HOLD : (reason removed)`, `WAIT FOR PROBE CARD`, `#1A/#1B`)
- ตรวจแล้ว: กฎให้ผล **เหมือนข้อมูลจริงทุกแถว** (14 snapshots × 4 ชุด option, 689 แถว, ต่าง 0) และ tests 23/23 ทั้งก่อน-หลัง
- **ไม่ได้ใส่:** ข้อมูล EWB จริง, บันทึกสังเกตการณ์ดิบ (มีชื่อคน), ตัวเลขต้นทุน, เล่มรายงาน/สไลด์ → ถามผู้เขียน

ผู้เขียน: [@Chokylion](https://github.com/Chokylion) — IE co-op project (DMAIC)
