# Product Risk Register - CampusMart

คะแนนเป็นการประเมินเบื้องต้น โอกาสและผลกระทบใช้ระดับ 1–3 โดย Level = Likelihood × Impact

| ID | Risk (as a failure) | Linked items | Likelihood (1–3) | Impact (1–3) | Level | Mitigation: test level, type and technique |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | ผู้ซื้อสองคนจองสินค้าชิ้นเดียวกันพร้อมกัน | F5 | 3 | 3 | 9 | Integration; Functional; State Transition และจำลองการจองพร้อมกัน |
| R2 | สินค้าไม่กลับมาพร้อมขายหลังยกเลิกการจอง | F6,F7,F9 | 2 | 3 | 6 | Integration; Functional; State Transition |
| R3 | การจองค้างเกิน 24 ชั่วโมงไม่ถูกยกเลิกอัตโนมัติตามรอบงาน | F7 | 2 | 3 | 6 | Unit / Integration; Functional; Boundary Value Analysis |
| R4 | ผู้ซื้อยกเลิกการจองได้หลังพ้น 3 ชั่วโมง | F6 | 2 | 3 | 6 | Unit; Functional; Boundary Value Analysis |
| R5 | เมื่อยืนยันรับสินค้าแล้ว สถานะดีลเปลี่ยนผิด | F8 | 2 | 3 | 6 | Integration / E2E; Functional; State Transition |
| R10 | ผู้ใช้ลงขายหรือจองสินค้าได้ทั้งที่ข้อมูลไม่ครบ | F1, F2, F3, F5 | 2 | 3 | 6 | Integration; Functional; Decision Table |
| R6 | รูปสินค้าไม่แสดงหลังบันทึกประกาศสำเร็จ | F3 | 2 | 2 | 4 | Integration / E2E; Functional; ตรวจการบันทึกและแสดงรูป |
| R7 | ผลค้นหาหรือหมวดหมู่สินค้าไม่ตรง | F4 | 2 | 2 | 4 | Integration; Functional; Equivalence Partitioning |
| R8 | ข้อความแชตที่ส่งแล้วไม่ขึ้น | F8 | 2 | 2 | 4 | E2E; Functional; Scenario-based Testing |
| R9 | หน้าตลาดโหลดช้าเมื่อมีผู้ใช้พร้อมกันจำนวนมาก | F4 | 2 | 2 | 4 | System; Performance; k6 Load Test |
| R11 | เรื่องติดต่อที่แก้ไขแล้วค้างอยู่ในรายการกำลังดำเนินการ | F11 | 2 | 2 | 4 | E2E; Functional; State Transition |
| R12 | ผู้ใช้มือถือมองไม่เห็นหรือกดปุ่มจองสินค้าได้ยาก | F5 | 2 | 2 | 4 | System; Usability; Exploratory Testing |
