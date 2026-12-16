# 01 — Process flow: MH ใน Wafer Sort CSP

> **EN.** One lot travels die bank → MH station → tester → MH station → QA → die bank. MH decide which lots to withdraw by reading the planner board (EWB). This page lists the steps, who owns each one, how to read an EWB row, and the minimum data the list needs.

## 1. คำที่ใช้
| คำ | ความหมาย |
|---|---|
| Wafer sort | probe ทุก die บน wafer; die ที่ fail ถูก mark ใน ink map |
| Tester | เครื่อง probe; CSP มี 84 เครื่องในระบบ, รันอยู่ 82 (DOT, EAGLE, TERUFLEX, MICROFLEX, LTX) |
| Lot | กล่อง wafer ≤ 25 แผ่น; 1 ล็อตรันบน 1 tester |
| Die bank | ที่เก็บล็อตก่อน test (rack เช่น `M1-09-06`, `D1-04-02`) |
| MH | material handler: **3 คน/กะ** ใน CSP, กะ 07–19 / 19–07 |
| Withdraw (เบิก) | ขอล็อตจาก die bank ใน EDS (~3 นาที/ล็อต) แล้วไปรับ |
| EWB | หน้าเว็บของ planning: ต่อ tester มีแถวล็อตเรียงตามแผน |
| REM | ชั่วโมงที่เหลือของล็อต = wafer ที่เหลือ × ชั่วโมงต่อ wafer (HPW@UTIL) |
| Round (รอบ) | การเบิก 1 ครั้ง: วันนี้ 2 รอบ/วัน 07:00 (กะเช้า) และ 19:00 (กะดึก); กะเช้าเบิกได้ถึง 11:00 |

## 2. Flow ของ 1 ล็อต (die bank → die bank)
```
[0 ตัดสินใจ] ─► [1 เบิก EDS] ─► รอ die bank 1.3–2 ชม. ─► [2 รับที่ pass box]
      ─► [3 เช็คล็อต + setup sheet + ink map + วาง rack] ─► [4 Ricmar canister→FOUP]
      ─► operator มารับล็อตไปเข้า tester ─► [5 test] ─► Check Map ทุก step
      ─► operator เอาล็อตที่จบมาคืน MH ─► N2 cabinet รอเอกสาร ─► [6 Prepare for QA]
      ─► QA (CSP) / Visual (Standard) ─► MH เอาคืน die bank
```
| # | ขั้น | รายละเอียด | ประเภท |
|---|---|---|---|
| 0 | **ตัดสินใจ** | ไล่ดู 80+ tester บน EWB, บวก REM ด้วยตา, เช็คกับระบบอื่น, ตัดสินด้วย "+6" → **90+ นาที/รอบ** | งานคิด (โปรเจกต์นี้ตัดออก) |
| 1 | เบิก | ขอล็อตใน EDS ~3 นาที/ล็อต; ล็อตจริงมาถึงทีหลัง (die bank 1.3–2 ชม.; เคยเห็นรอ ≥ 87 นาที) | MH + รอ |
| 2 | รับล็อต | เดินไป pass box (กล่องส่งของระหว่าง wafer sort ↔ die bank) ใส่รถเข็น กลับ MH station; ขนหลายล็อตต่อเที่ยว; เทียบ lot กับ traveler ทั้ง batch | MH + เดิน |
| 3 | เตรียม | เช็ค lot no. / qty / เอกสาร, print setup sheet, สร้าง ink map, วางใน rack รอเครื่องว่าง | MH |
| 4 | Ricmar | เปลี่ยน canister → FOUP; MH แค่ใส่-เอาออก ระหว่างรันเป็นเวลาเครื่อง (MH ไปทำงานอื่น) | MH + เครื่อง |
| — | Hardware | ถ้าต้องเปลี่ยน hardware: MH เปิด ticket → operator ไปเอา hardware → ทีม tech เปลี่ยน | ไม่ใช่งาน MH |
| 5 | Test | tester รัน; **หลังจบทุก step MH ต้อง Check Map** (เทียบ 3 แหล่ง: IGS, Camstar, Test Summary ลง Excel — copy ไม่ได้) ก่อนไป step ถัดไป; fail → hold | MH (Check Map) |
| 6 | ปิดล็อต | ล็อตจบ → operator เดินเอามาคืน MH → N2 cabinet → **Prepare for QA** (เช็คเอกสาร, web scan, fail → hold) → QA → MH เอาคืน die bank (บางล็อตผ่าน Ricmar ขากลับ) | MH |

**MH pre-stage อยู่แล้ว:** ดูว่าเครื่องรันถึงราวแผ่น 24/25 แล้วไปเบิกล็อตถัดไปมารอ → เวลารอใน rack เป็นเวลาของ *ล็อต* ไม่ใช่คนยืนรอ

## 3. ใครทำอะไร
| บทบาท | งาน |
|---|---|
| **MH** | ตัดสินใจ + เบิก, ขนล็อต, เช็คล็อต, setup sheet + ink map, load/unload Ricmar, Check Map, Prepare for QA, คืน die bank, อัปเดต EWB |
| **Operator** | รันเครื่อง, **มารับล็อตที่ MH station** และเอาล็อตที่จบมาคืน, ไปเอา hardware |
| **ทีม tech** | เปลี่ยน hardware บนเครื่อง |
| **Planning** | วางลำดับล็อตบน EWB |

## 4. EWB อ่านยังไง
หน้า EWB = ต่อ tester มี header + แถวล็อตเรียงตามแผน (บนลงล่าง). ตัวอย่างจาก demo (ตัดบางแถว/คอลัมน์):
```
DOT-007 (aka ), Expedite Cap :
DOT-007 (PROBER: NONE , PROD LINE: NONE , TESTER STATUS: Active @ 78%)
lot       product     wafers       HPW           REM   location  comments
LOT-0977  DEVICE-011  25.0 / 0.0   0.01 / 0.01   0.0   SRT       NO COMMENTS   ← จบแล้ว
LOT-1183  DEVICE-011  25.0 / 11.0  0.21 / 0.33   3.6   SRT       NO COMMENTS   ← กำลังรัน (SRT ล่างสุดที่ wafer เหลือ > 0)
LOT-1184  DEVICE-011  25.0         0.21 / 0.33   8.3   KANBAN    NO COMMENTS   ← เบิกมารอหน้าเครื่องแล้ว
LOT-1185  DEVICE-011  23.0         0.42 / 0.64   14.7  M1-0…     NO COMMENTS   ← ล็อตถัดไป อยู่ใน die bank
```
ชั่วโมงที่เหลือของ DOT-007 = 3.6 (กำลังรัน) + 8.3 (KANBAN) ≈ 11.9 ชม. → ล็อตถัดไปคือ LOT-1185

| คอลัมน์ | ความหมาย |
|---|---|
| wafers `25.0 / 11.0` | ทั้งหมด / ที่เหลือ |
| HPW `0.21 / 0.33` | ชั่วโมงต่อ wafer ที่ 100% / ที่ utilisation จริง (ใช้ตัวหลัง) |
| REM | ชั่วโมงที่เหลือ = wafer ที่เหลือ × HPW@UTIL |
| Location | ล็อตอยู่ไหน (ตารางล่าง) |
| Comments | `HOLD :` = ห้ามเบิก; `#1A` / `#1B` = head A/B (นับแยก) |

| Location | ความหมาย | ในกฎ |
|---|---|---|
| `SRT`, `SORT` | อยู่บน tester | แถวล่างสุดที่ wafer เหลือ > 0 = กำลังรัน; ยังไม่เริ่ม = รอหน้าเครื่อง |
| `KANBAN`, `STAGING` | เบิกแล้ว รอหน้าเครื่อง | นับชั่วโมงรวมเข้า "ชั่วโมงที่เหลือ" |
| rack เช่น `M1-09-06`, `D1-04-02_S1` | อยู่ใน die bank | เป็นล็อตถัดไปให้เบิกได้ |
| `DB`, `SITE-A…D` | อยู่คลัง / site อื่น | เบิกได้ |
| `RETURN TO DB` | กำลังคืน | ข้าม |
| `PERSON` | อยู่กับคน (ชื่อถูกลบใน repo นี้) | ไม่ใช่ใน die bank |
| ว่าง | ไม่มีตำแหน่ง | ถ้าไม่มี REM ด้วย = ไม่อยู่บน floor, ข้าม |

## 5. Data contract — ข้อมูลที่โปรแกรมต้องการ
**แบบที่ดีที่สุด (ขอ IT):** ต่อ tester 1 ตัวเลข = **ชั่วโมงงานที่เหลือ** (running REM + ล็อตที่รอหน้าเครื่อง) + ล็อตถัดไปและตำแหน่ง

**แบบที่ demo ใช้ตอนนี้** (`rule.js` → `decide(snapshot, options)`), ตัวอย่าง:
```json
{ "stamp": "2026-11-10T07:22",
  "testers": [
    { "tester": "DOT-007", "status": "Active",
      "lots": [
        { "lot": "LOT-1183", "total": 25, "actRem": 11, "hpw": "0.21 / 0.33", "remUtil": 3.6,
          "location": "SRT", "comments": "NO COMMENTS" } ] } ] }
```
ฟิลด์ที่กฎใช้จริง: `stamp`, `tester`, `status`, `lot`, `total`, `actRem`, `hpw`, `remUtil`, `location`, `comments` (ที่เหลือใน JSON ใช้แค่แสดงผล)

## 6. กฎ "+6" ของ MH (วันนี้)
- พูดว่า: "เบิกถ้า tester จะหมดงานก่อน 01:00" (19:00 + 6 ชม.) = ดูล่วงหน้า 18 ชม. จาก 07:00
- เขียนเป็นกฎแล้วเทียบกับที่ MH เบิกจริง (6 วัน, 13–21 Oct): ตรง **46 / 75 ล็อต (61%)**
- ล็อตที่ MH เบิกแต่หมดหลัง 01:00: **18 / 75 (24%)** (หมด 01:20–08:03)
- พฤติกรรมจริง (352 tester-days): เหลือ ≤ 24 ชม. ตอน 06:00 → ได้ล็อต **65%** (64/98); เหลือ > 24 ชม. → **4%** (10/254)
- สรุป: MH ดูล่วงหน้าประมาณ 1 วันอยู่แล้ว → ลิสต์ 24 ชม. ให้ล็อตชุดเดียวกัน WIP ไม่มากกว่าเดิม แค่เวลาตัดสินใจหายไป
