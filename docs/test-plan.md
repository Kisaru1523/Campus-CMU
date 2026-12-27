# Assignment 1 (A1): Test Plan — CampusMart

Submitted by: วิศรุต สาดา (630612110) — Test Plan for CampusMart (cross-project testing assignment)  
Group reference: สุกฤษฎี อากรสกุล (630610649, SUT: CampusMart) | วิศรุต สาดา (630612110, SUT: SHOP I HAVE DEVICE)

## 1. Context and scope

CampusMart เป็นแพลตฟอร์มซื้อขายสินค้ามือสองภายในชุมชนนักศึกษา มช. ที่รองรับการลงประกาศสินค้า ค้นหา/กรอง การจอง และจัดการสถานะการซื้อขาย ผู้ใช้งานหลักคือนักศึกษามหาวิทยาลัยเชียงใหม่ (ผู้ซื้อ/ผู้ขาย) และผู้ดูแลระบบ (ADMIN) แผนทดสอบนี้อ้างอิง repository <https://github.com/TANG64CPE/Campus-CMU> (อัปเดตลิงก์ fork/commit ของผู้ส่งเมื่อติด tag `A1`) บน branch `main` ที่ commit `93c485e` (อ้างอิง tag `a1` สำหรับรอบ A1)

### Assumptions and constraints
- ทดสอบบนสภาพแวดล้อมจำลองและฐานข้อมูลทดสอบ แยกจากข้อมูลจริงและไม่กระทบ production
- ใช้ข้อมูลสังเคราะห์ (synthetic data) ทั้งหมดตาม PDPA ไม่มีข้อมูลส่วนตัวจริงของนักศึกษา
- เวอร์ชันโค้ดอ้างอิงคือ commit `93c485e`; หากมีการแก้โค้ดหรืออัปเดต tag ใน A2–A4 จะบันทึกใน Appendix A
- รายการนอกขอบเขต (`F8–F9`) ไม่นับเป็น defect ของระบบหลักในรอบนี้

### Table 1: Test items and scope

| ID | User story or feature | In or out of scope | Reason or note |
| :--- | :--- | :--- | :--- |
| F1 | เข้าสู่ระบบและตรวจสอบสิทธิ์ | In | จุดเริ่มต้นและคุมสิทธิ์การจอง |
| F2 | จัดการโปรไฟล์และข้อมูลติดต่อ | In | จำเป็นก่อนอนุญาตให้จองสินค้า |
| F3 | ลงขายและจัดการสินค้า | In | ฟีเจอร์หลักของฝั่งผู้ขาย |
| F4 | ค้นหาและกรองสินค้า | In | เส้นทางหลักที่ผู้ซื้อใช้หาของ |
| F5 | จองสินค้า | In | User Story ที่ใช้ใน AT1 |
| F6 | ยกเลิก/จัดการสถานะการจองและคืนสต๊อก | In | ความพร้อมขายของสินค้า |
| F7 | แชตและยืนยันรับสินค้า | In | ติดตามและปิดดีล |
| F8 | การชำระเงินจริง / เกตเวย์ภายนอก | Out | ชำระ/ตกลงนอกระบบหรืออยู่นอกขอบเขต |
| F9 | บริการภายนอก (เช่น OAuth/SSO ฝั่งผู้ให้บริการ) | Out | Third-party dependency; ทดสอบเฉพาะส่วนเชื่อมต่อของระบบ |

## 2. Product risks

ดูรายละเอียดตารางความเสี่ยงฉบับเต็มที่ `docs/risks.md` (`R1–R9`, เรียงตาม Level จาก 9 ลงมา 3 โดยมี non-functional risks ใน `R5` และ `R7`)

## 3. Test strategy

แผนทดสอบขับเคลื่อนด้วยความเสี่ยงใน Section 2 โดยความเสี่ยงระดับสูงจะถูกทดสอบก่อนและเข้มข้นกว่า จัดสัดส่วน Test Pyramid คร่าวๆ เป็น Unit ~50%, API/Integration ~35% และ UI/E2E ~15% ครอบคลุม functional, regression, security และ performance (ส่วน usability/accessibility ตรวจเบื้องต้นคู่กับ exploratory และไม่มีฟีเจอร์ AI ของระบบหลักใน scope) โดยทำ automation ใน CI ตามตารางที่ 3 และเก็บเคสซับซ้อน/มุมมองผู้ใช้จริงไว้ทำ manual หรือ exploratory

AI Checking: ใช้ AI ช่วยระดมไอเดียเคส, ร่างโครงเทส และชี้จุดเสี่ยงจากโค้ด ก่อนนำไปใช้จริงจะอ่านเทียบกับกฎใน repository ลบสมมติฐานที่เดาเองออก และยืนยันด้วยการรันเทสใน local/CI ทุกครั้ง

### Table 3: Approach by test level

| Test level | What is tested | Techniques | Automated or manual | Tools | Risks covered |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Unit | กฎตรวจความครบถ้วนของโปรไฟล์/ช่องทางติดต่อ, เงื่อนไขสิทธิ์ผู้จอง, การคำนวณ/ตรวจขอบเขตจำนวนสินค้า | EP, BVA, branch coverage | Automated in CI | Vitest / Jest + coverage report | R2, R4, R6 |
| API / integration | การจองพร้อมกัน (concurrency/idempotency), เปลี่ยนสถานะการจองและคืนสต๊อก, ตรวจสิทธิ์/โทเคนข้ามบัญชี, กรอง/ค้นหา | State transition, decision table, EP, negative/authz tests | Automated in CI | Supertest / Vitest | R1, R2, R3, R4, R5, R9 |
| System / UI (E2E) | โฟลว์ลงขาย/อัปโหลดและจัดลำดับรูป, จองสินค้า, แชตและยืนยันรับสินค้า | Scenario-based, BVA, end-to-end flows | Automated (smoke/core) + manual check | Playwright | R1, R6, R8 |
| Non-functional | เวลาโหลดหน้าตลาด/ค้นหาภายใต้โหลด, การเข้าถึงสิทธิ์และข้อมูลข้ามผู้ใช้ | Load test, security/access review | Semi-automated / scheduled | k6, OWASP/auth checklist | R5, R7 |
| Exploratory | เคสหลุดขอบ เช่น สลับหน้าจอเร็ว, กดซ้ำตอนเน็ตแกว่ง, มุมมองผู้ใช้จริงบนมือถือ | Session-based / charter exploratory testing | Manual | Browser DevTools, GitHub Issues | R1, R6, R7, R8 |

## 4. Entry and exit criteria

### Table 4: Criteria

| Type | Criterion | How it is measured | Checked in |
| :--- | :--- | :--- | :--- |
| Entry | ระบุ commit/tag อ้างอิง, environment พร้อม และ smoke test ผ่านครบ | บันทึก commit hash + CI/smoke run ผ่าน 100% | A2, A3, A4 |
| Entry | มี seed/synthetic test data และข้อมูลติดต่อ/บัญชีทดสอบครบตาม scope | สคริปต์ seed รันสำเร็จและไม่พบข้อมูลจริง | A2, A3, A4 |
| Exit | Branch coverage ≥ 80% ในโมดูลที่เลือกทดสอบ | รายงาน coverage จากตัวรันเทส/CI | A2, A4 |
| Exit | Pass rate ≥ 95% (และไม่มีเคสที่ยังไม่รันใน scope หลัก) | (จำนวนผ่าน / จำนวนเทสทั้งหมด) × 100 | A4 |
| Exit | ไม่มี open defects ระดับ Critical หรือ High ค้างอยู่ | GitHub Issues กรองตาม label severity | A4 |
| Suspend / resume | พักเมื่อ build/deploy ล้มเหลว, ฐานข้อมูลทดสอบพัง หรือเจอ blocker ที่กระทบ scope หลัก; เริ่มใหม่เมื่อแก้ต้นเหตุและ smoke test ผ่านครบ | บันทึกสาเหตุ/เวลาใน issue หรือ log และผลตรวจซ้ำ | A2, A3, A4 |

## 5. Test environment and test data

### Table 5: Environments

| Environment | Purpose | Who sets it up | Test data and how it is reset |
| :--- | :--- | :--- | :--- |
| Local | รัน unit/integration tests ระหว่างพัฒนา และตรวจกฎจอง/โปรไฟล์ | แต่ละคนในทีม | Fixtures ใน `tests/` และ seed script/DB แยกเฉพาะเครื่อง; รีเซ็ต/สร้างใหม่ทุกรอบ |
| CI (GitHub Actions) | รัน unit, API/integration tests และตรวจ coverage อัตโนมัติทุก push/PR | สุกฤษฎี อากรสกุล | Ephemeral/in-memory หรือ DB ชั่วคราวใน workflow; ล้างและ seed ใหม่ทุก job |
| Staging | ทดสอบ E2E, smoke test และ performance/load เบื้องต้นใกล้เคียงของจริง | วิศรุต สาดา | Synthetic snapshot แยกจากข้อมูลจริง; รีเซ็ตเฉพาะฐานข้อมูลทดสอบหลังรอบเทส |

### Test data, PDPA และ Secrets
- ใช้ข้อมูลจำลอง (synthetic data) ทั้งหมดตาม PDPA ไม่มีข้อมูลจริงของนักศึกษา: บัญชี `STUDENT` (ครบและไม่ครบช่องทางโซเชียล), บัญชี `ADMIN`, สินค้าที่มีสต็อก/หมดสต็อก/รูป 0–6 รูป และรายการจองสถานะ `PENDING` / `COMPLETED`
- สร้างผ่าน seed script/fixtures และรีเซ็ตเฉพาะฐานข้อมูลทดสอบหลังทุกรอบ
- ห้ามใส่รหัสผ่าน, API key หรือข้อมูลลับในเอกสาร/repo/AI เก็บค่าลับไว้ใน GitHub Actions Secrets หรือ `.env` เฉพาะเครื่อง

## 6. Schedule, roles and defect management

### Table 6: Schedule

| Milestone | Estimation (3-point method) | Main testing work | Lead |
| :--- | :--- | :--- | :--- |
| A2 Test design | ~10–12 hrs (O: 8, M: 11, P: 16) | Black-box and white-box design, unit tests, RTM | Test Lead — วิศรุต สาดา |
| A3 Automation and CI | ~12–14 hrs (O: 9, M: 13, P: 20) | UI and API automation, CI pipeline | Automation Lead — สุกฤษฎี อากรสกุล |
| A4 Execution and completion report | ~8–10 hrs (O: 6, M: 9, P: 14) | Full run, non-functional tests, completion report | Test Lead — วิศรุต สาดา |

### Defect management
- บันทึก defect ทั้งหมดที่ GitHub Issues พร้อมอ้างอิง commit/tag และ Risk ID (`R1–R9`)
- ใช้ label ความรุนแรง `severity:critical`, `severity:high`, `severity:medium`, `severity:low` คู่กับ label ประเภท (`type:functional`, `type:security`, `type:performance`, `type:ui`)
- ทุก issue ต้องมี steps to reproduce, expected/actual result, environment และ evidence (log/screenshot)
- ผู้ยืนยันการแก้ไขคือผู้เขียนเทสหรือ Test Lead ที่เปิด issue โดยต้องรันเทสซ้ำและตรวจ regression ก่อนปิด

## 7. Traceability seed

อ้างอิงไฟล์ `docs/rtm.csv`

| Item | Risks | Planned technique | Test case IDs (filled in A2) | Status (filled in A4) |
| :--- | :--- | :--- | :--- | :--- |
| F1 | R2, R5 | Role & negative/authz tests | | |
| F2 | R4 | Decision table, EP | | |
| F3 | R5, R6 | BVA, negative/authz tests | | |
| F4 | R7, R9 | EP, k6 load test | | |
| F5 | R1, R2, R4 | State transition, concurrency/idempotency | | |
| F6 | R1, R3 | State transition | | |
| F7 | R5, R8 | Scenario-based, state transition | | |

## 8. Peer review

### Table 8: Peer review record

| # | Reviewer comment | Section | Accepted or rejected | Change made or reason |
| :---: | :--- | :---: | :--- | :--- |
| 1 | บางข้อใน Risk register ยังเขียนเป็นฟีเจอร์มากกว่าอาการล้มเหลว | 2 | Accepted | ปรับถ้อยคำให้เป็นผลลัพธ์ความล้มเหลวและเรียง Level ใหม่ |
| 2 | Traceability seed ในตาราง 7 ยังมีลิงก์ฟีเจอร์ Out of scope ปนอยู่ | 7 | Accepted | คัดเฉพาะ `F1–F7` ที่อยู่ใน scope และจัดตรงกับ `docs/rtm.csv` |
| 3 | แนะนำให้เพิ่มเกณฑ์โหลดเทสแยกใน Exit criteria | 4 | Rejected | คงไว้เป็น non-functional target ใน Section 3 ก่อน เพราะยังไม่มี baseline ของ staging |

Reviewing group: [ใส่ชื่อหรือเลขกลุ่มที่รีวิวในคาบ 24 ธ.ค.]

## 9. Note how later assignment builds on this assignment

- A2 designs tests for the Section 2 risks and completes the Section 7 traceability seed (`docs/rtm.csv`).
- A3 automates what Section 3 says to automate.
- A4 checks results against the Section 4 exit criteria.
- Appendix A has a change log, so the plan stays a living document that students update in later assignments.

## Appendix A: Links and change log

- Repository: `<URL-fork-ของบัญชีคุณ>` (ฐานอ้างอิง: `https://github.com/TANG64CPE/Campus-CMU`), tag `a1`
- SUT under test: CampusMart (no public staging URL yet; local/Docker reference at commit `93c485e`, tag `a1`)
- Files: `docs/test-plan.md`, `docs/risks.md`, `docs/rtm.csv`

### Table A.1 Change log

| Date | Tag | Section | What changed and why |
| :--- | :--- | :--- | :--- |
| 27 Dec 2026 | a1 | All | Initial A1 test plan for CampusMart aligned with commit `93c485e` and peer review updates |

## Appendix B: AI use statement

### Table B.1 Student #1 (วิศรุต สาดา)

| Which tools used | What for | What was checked or changed |
| :--- | :--- | :--- |
| Gemini | ช่วยตรวจทานไฟล์ AT1 Part 1, ร่างโครง Sections 1–8 และ `docs/rtm.csv` สำหรับ CampusMart | ตรวจความสอดคล้องกับ `F1–F7`, แก้คำผิด/จุดว่าง และจัดรูปแบบไฟล์ `docs/` |
| GitHub Copilot | ช่วยสรุปจุดเสี่ยงเบื้องต้นจากโครงสร้าง/ไฟล์ของโปรเจกต์ | ตรวจสอบว่ามีฟีเจอร์อยู่จริงใน repo และปรับข้อความให้เป็นอาการล้มเหลว |

## Appendix C: Contribution

### Table C.1 Tester's role(s): วิศรุต สาดา (Test Analyst)

| Section(s) | What I did | Evidence (commits, issues, review comments) |
| :--- | :--- | :--- |
| 1–6, Appendix A | กำหนดขอบเขต `F1–F9`, สร้าง Risk register `R1–R9`, วาง Test strategy, Entry/Exit criteria, สภาพแวดล้อม/ข้อมูลทดสอบ, แผน A2–A4 และ defect workflow | `docs/test-plan.md`, `docs/risks.md`, tag `a1` |
| 7–8, Appendices B–C | ผูก Traceability seed ของฟีเจอร์ที่อยู่ในขอบเขต, บันทึกผล Peer review, AI use statement และ Contribution | `docs/test-plan.md`, `docs/rtm.csv`, tag `a1` |

### Table C.2: Another member's role(s): สุกฤษฎี อากรสกุล (Automation Lead)

| Section(s) | What I did | Evidence (commits, issues, review comments) |
| :--- | :--- | :--- |
| 1, 5, Appendix A | ยืนยันบริบทระบบ, รายการฟีเจอร์ `F1–F9` และรายละเอียดโครงสร้าง repo/CI ของ CampusMart | `Campus-CMU` reference, group discussion |
| 6, 8, Appendix B | ตรวจความถูกต้องของกฎธุรกิจ/สถานะการจอง และร่วมทบทวนคอมเมนต์จาก peer review | Peer review notes, group check |
```[cite: 34, 35, 36, 37, 38, 39, 40, 41, 42]