# CampusMart - A1 Test Plan

ผู้จัดทำ ณัฐศุพัฒน์ เทียมปาน (640612184)  
สมาชิกกลุ่ม พงศ์ภรณ์ สีทอง (650612091) — SUT ของสมาชิก icn_freeze  

## 1. Context and scope

CampusMart เป็นเว็บตลาดซื้อขายสินค้ามือสองสำหรับนักศึกษามหาวิทยาลัยเชียงใหม่ ผู้ขายลงประกาศและผู้ซื้อค้นหา จองสินค้า และติดต่อเพื่อนัดรับได้ ระบบรองรับแชต การยืนยันรับสินค้า และการจัดการเรื่องติดต่อโดยผู้ดูแล การชำระเงินเกิดขึ้นโดยตรงระหว่างคู่ค้านอกระบบ

Repository: https://github.com/TANG64CPE/Campus-CMU  

| ID | User story or feature | Scope | Reason or note |
| --- | --- | --- | --- |
| F1 | เข้าสู่ระบบ CMU และโหลดโปรไฟล์ | In | จุดเริ่มต้นการใช้งาน |
| F2 | จัดการโปรไฟล์ | In | จำเป็นต่อการจองและลงขาย |
| F3 | ลงขายและจัดการสินค้า | In | ข้อมูลประกาศหลัก |
| F4 | ค้นหาและกรองสินค้า | In | ช่วยผู้ซื้อพบสินค้า |
| F5 | จองสินค้า | In | กระบวนการหลักของดีล |
| F6 | ยกเลิกการจองภายใน 3 ชั่วโมง | In | คืนสถานะพร้อมขาย |
| F7 | ยกเลิกการจอง PENDING อัตโนมัติเมื่อค้างเกิน 24 ชั่วโมงตามรอบงาน | In | งานตามเวลาของระบบ |
| F8 | แชตและรับสินค้า | In | ติดตามและปิดดีล |
| F9 | รายงานผู้ซื้อไม่มาตามนัด | In | ยกเลิกการจองและคืนสถานะสินค้า |
| F11 | จัดการผู้ใช้และเรื่องติดต่อผ่าน Admin | In | ติดตามสถานะเรื่องติดต่อ |
| F10 | จ่ายเงิน | Out | คู่ค้าชำระกันนอกระบบ |


## 2. Product risks

ดูตารางความเสี่ยง 12 ข้อที่เรียงตามระดับใน [risks.md](risks.md)

## 3. Test strategy

| Test level | What is tested | Techniques | Automated or manual | Tools | Risks covered |
| --- | --- | --- | --- | --- | --- |
| Unit | กฎเวลา 3/24 ชั่วโมง | Boundary Value Analysis, branch coverage | อัตโนมัติ | Vitest | R3, R4 |
| Integration | การจองพร้อมกัน สถานะหลังยกเลิก และข้อมูลติดต่อ | State Transition, Decision Table | อัตโนมัติ | Vitest | R1, R2, R10 |
| Integration | ค้นหาและกรอง | Equivalence Partitioning | อัตโนมัติ | Vitest | R7 |
| E2E | ลงขาย ดูรูป แชต ยืนยันรับสินค้า และสถานะเรื่องติดต่อ | Scenario-based, State Transition | อัตโนมัติ | Playwright | R5, R6, R8, R11 |
| Performance | หน้าตลาดเมื่อมีผู้ใช้จำลองพร้อมกัน | Load Testing | อัตโนมัติที่เสนอ | k6 | R9 |
| Exploratory | การใช้งานปุ่มจองบนมือถือ | Exploratory Testing | ด้วยมือ | เบราว์เซอร์ | R12 |


## 4. Entry and exit criteria

| Type | Criterion | How it is measured | Checked in |
| --- | --- | --- | --- |
| Entry | Frontend, Backend และฐานข้อมูลพร้อม | เปิดหน้าเว็บและโหลดข้อมูลจำลองได้ | A2, A4 |
| Entry | ระบุ commit และ Smoke Test ผ่านครบ | บันทึก commit และผลรัน | A3, A4 |
| Exit | Branch coverage ≥ 80% ของโมดูลที่เลือก | รายงาน coverage ของ Vitest | A2, A4 |
| Exit | Pass rate ≥ 95% | จำนวนผ่าน ÷ จำนวนที่รัน × 100 และรายงานจำนวนที่ยังไม่ได้รัน | A4 |
| Exit | Critical / High ค้าง 0 รายการ | ตรวจรายการ GitHub Issues | A4 |
| Suspend / resume | พักเมื่อระบบหรือฐานข้อมูลไม่พร้อม เริ่มใหม่เมื่อ Smoke Test ผ่านครบ | บันทึกเหตุและผลตรวจซ้ำ | ทุกครั้ง |

## 5. Test environment and test data

| Environment | Purpose | Who sets it up | Test data and how it is reset |
| --- | --- | --- | --- |
| Local | ทดสอบกฏและเส้นทางใช้งาน | พงศ์ภรณ์ | เตรียม PostgreSQL ทดสอบใช้ seed หรือ fixtures ใหม่ในฐานข้อมูลทดสอบ |
| CI | รัน Unit และ Integration เมื่อเปลี่ยนโค้ด | พงศ์ภรณ์และณัฐศุพัฒน์ | ใช้ฐานข้อมูลชั่วคราวแต่ละรอบ |
| Staging | ทดสอบเส้นทางใช้งานครบวงจร | พงศ์ภรณ์ | ใช้ชุดข้อมูลจำลองแยกจากข้อมูลจริงและรีเซ็ตเฉพาะฐานข้อมูลทดสอบ |

เตรียมผู้ซื้อสองราย ผู้ขายหนึ่งราย ผู้ดูแลหนึ่งราย สินค้าพร้อมขายและจองแล้ว รวมถึงการจองใกล้ครบเวลา ใช้ข้อมูลสมมติทั้งหมด เก็บค่าลับสำหรับ CI ใน GitHub Actions Secrets และไม่ใส่รหัสผ่านหรือ API keys ในรายงานหรือ repository

## 6. Schedule, roles and defect management

เวลาประมาณเป็นชั่วโมง ใช้สูตร (O + 4M + P) ÷ 6

| Milestone | Estimation (3-point method) | Main testing work | Lead |
| --- | --- | --- | --- |
| A2 Test design / 14 ก.พ. 2027 | O = 4h, M = 8h, P = 12h  => 8h | ออกแบบ Black-box / White-box, Unit และ RTM | ณัฐศุพัฒน์ |
| A3 Automation and CI / 28 ก.พ. 2027 | O = 8h, M = 12h, P = 20h => 12.7h | UI and API automation, CI pipeline | พงศ์ภรณ์ (Automation Lead) |
| A4 Execution and completion report / 14 มี.ค. 2027 | O = 6h, M = 10h, P = 16h => 10.3h | Full run, non-functional tests, completion report | พงศ์ภรณ์ |

- บันทึกข้อบกพร่องใน GitHub Issues พร้อมประเภทและระดับ Critical, High, Medium, Low
- ระบุขั้นตอนทำซ้ำ ผลที่คาดหวัง ผลจริง สภาพแวดล้อม และหลักฐาน
- ผู้ทดสอบตรวจซ้ำหลังเจ้าของโครงการแก้ไข และปิด Issue เมื่อผลผ่าน

## 7. Traceability seed

เติม Test case IDs ใน A2 และ Status ใน A4

| Item | Risks | Planned technique | Test case IDs | Status |
| --- | --- | --- | --- | --- |
| F1 | R10 | Scenario-based (โหลดโปรไฟล์หลังเข้าสู่ระบบ) |  |  |
| F2 | R10 | Decision Table |  |  |
| F3 | R6, R10 | BVA, ตรวจการแสดงรูป |  |  |
| F4 | R7, R9 | EP, Load Testing |  |  |
| F5 | R1, R10, R12 | State Transition, Usability |  |  |
| F6 | R2, R4 | BVA, State Transition |  |  |
| F7 | R3, R2 | BVA, State Transition |  |  |
| F8 | R5, R8 | State Transition, Scenario-based |  |  |
| F9 | R2 | State Transition |  |  |
| F11 | R11 | State Transition |  |  |

## 8. Peer review

รอกรอกข้อเสนอแนะที่ได้รับจริง พร้อมการตัดสินใจและเหตุผล

| # | Reviewer comment | Section | Accepted or rejected | Change made or reason |
| --- | --- | --- | --- | --- |

ผู้ตรวจ [กรอกหลังตรวจ]

## Appendix A - Links and change log

- Repository https://github.com/TANG64CPE/Campus-CMU
- Tag เป้าหมาย `a1` (ยังไม่ยืนยันการสร้าง)
- Staging URL รอยืนยัน
- ไฟล์ `docs/test-plan.md`, `docs/risks.md`, `docs/rtm.csv`

| Date | Tag | Section | What changed and why |
| --- | --- | --- | --- |
| 27 Dec 2026 | a1 (planned) | All | First version |

## Appendix B — AI use statement

| Which tools used | What for | What was checked or changed |
| --- | --- | --- |
| ChatGPT | สรุปข้อกำหนด Assignment 1 | เปรียบเทียบกับใบงานและ Syllabus เพื่อระบุหัวข้อและกำหนดส่ง |
| ChatGPT | เสนอ Product Risks ของ CampusMart | ปรับ Risks ให้ตรงกับ README |
| ChatGPT | ตรวจ Test Strategy | ตรวจให้เทคนิคทดสอบเชื่อมกับ Risk ID และเติมเทคนิคของ E2E และ Performance |

## Appendix C — Contribution

### ณัฐศุพัฒน์ เทียมปาน (Test Analyst)

| Section(s) | What I did | Evidence (commits, issues, review comments) |
| --- | --- | --- |
| Section 1- 2 | กำหนดขอบเขต CampusMart และจัดทำ Product Risk Register | docs/test-plan.md, docs/risks.md |
| Section 3 - 7 | วางแผน การทดสอบ สภาพแวดล้อม ตารางงาน และ RTM | docs/test-plan.md, docs/rtm.csv |

### พงศ์ภรณ์ สีทอง (Automation Lead and Reviewer)

| Section(s) | What I did | Evidence (commits, issues, review comments) |
| --- | --- | --- |
| Cover ,section 1 | ตรวจสอบสมาชิก และ ตรวจสอบทบทวนฟิวเจอร์ In/Out of scope(F1-F10)ของ compusMart | ความคิดเห็นจากการทบทวนเอกสาร |
| Appendix B,C | ตรวจสอบความครบถ้วนของความเสี่ยงและความสอดคล้องของกลยุทธ์ทดสอบ | บันทึก Peer Review |

