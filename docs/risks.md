# Product Risk Register — CampusMart

คะแนนเป็นการประเมินเบื้องต้น โอกาสและผลกระทบใช้ระดับ 1–3 โดย Level = Likelihood × Impact (เรียงจากมากไปน้อย)[cite: 36, 37]

| ID | Risk (as a failure) | Linked items | Likelihood (1-3) | Impact (1-3) | Level | Mitigation: test level, type and technique |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| R1 | ผู้ซื้อสองคนจองสินค้าชิ้นเดียวกันพร้อมกันแล้วระบบรับจองทั้งคู่จนสต๊อกติดลบ | F5, F6 | 3 | 3 | 9 | Integration; functional; state transition + concurrency/idempotency test |
| R2 | ผู้ดูแลระบบหรือผู้ขายจองสินค้าของตัวเองได้สำเร็จ | F1, F5 | 2 | 3 | 6 | API/Integration; security/access control; role & negative boundary tests |
| R3 | ยกเลิกการจองแล้วสถานะสินค้าไม่กลับมาพร้อมขายแม้ยังมีสต็อกเหลือ | F6 | 2 | 3 | 6 | Integration; functional; state transition test |
| R4 | ผู้ซื้อที่ข้อมูลติดต่อไม่ครบ (ไม่มีช่องทางโซเชียล) ยังจองสินค้าได้ | F2, F5 | 2 | 3 | 6 | Unit/Integration; functional; decision table & equivalence partitioning |
| R5 | สิทธิ์/โทเคนหมดอายุหรือข้ามบัญชีแล้วยังแก้ไข/ลบประกาศหรือการจองของคนอื่นได้ | F1, F3, F7 | 2 | 3 | 6 | API/Integration; security; authorization & negative tests |
| R6 | รูปสินค้าหายหรือสลับลำดับผิดหลังอัปโหลด (เกิน/ไม่ครบ 5 รูป) | F3 | 2 | 2 | 4 | E2E/Integration; functional; boundary value analysis (0, 1, 5, 6 images) |
| R7 | หน้าตลาดหรือการค้นหาใช้เวลาโหลดเกิน 3 วินาทีเมื่อมีผู้ใช้พร้อมกันจำนวนมาก | F4 | 2 | 2 | 4 | System; performance; k6 load test |
| R8 | ข้อความแชตส่งไม่ถึงหรือยืนยันรับสินค้าแล้วสถานะดีลค้างไม่ปิดรอบ | F7 | 2 | 2 | 4 | E2E; functional; scenario-based & state transition test |
| R9 | ผลค้นหาหรือตัวกรองหมวดหมู่คืนรายการผิดพลาดเมื่อมีคำพิเศษหรือตัวกรองซ้อน | F4 | 1 | 3 | 3 | Integration; functional; equivalence partitioning |[cite: 36, 37]
