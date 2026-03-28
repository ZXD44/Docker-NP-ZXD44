# 🐳 Docker Learning Journey: จาก Zero สู่ Professional Stack

โปรเจกต์นี้คือคลังความรู้แบบ Step-by-Step สำหรับผู้เริ่มต้น (Beginners) ที่ต้องการเรียนรู้การใช้งาน Docker บน Linux/Kubuntu อย่างเป็นระบบ โดยแบ่งออกเป็น 2 ทักษะหลักที่ครอบคลุมการใช้งานจริงแบบ 100%

---

## 📂 โครงสร้างโปรเจกต์ (Learning Roadmap)

### 📦 [01-Docker-Starter-Kit](./01-Docker-Starter-Kit)
**เป้าหมาย:** เรียนรู้พื้นฐานการแพ็กของและเสกคอนเทนเนอร์
- ✅ **Dockerfile:** วิธีสร้าง Image ของตัวเองแบบ Step-by-step
- ✅ **Docker CLI:** 10 คำสั่งมหากาฬที่ต้องใช้ทุกวัน
- ✅ **Docker Compose:** วิธีการรันระบบเว็บ Nginx ง่ายๆ ในคำสั่งเดียว
- ✅ **Port Mapping:** การเชื่อมต่อโลกภายในตู้ กับพอร์ตเครื่องจริง (localhost)

### 🎓 [02-Docker-Pro-Stack](./02-Docker-Pro-Stack)
**เป้าหมาย:** เรียนรู้การจัดการระบบระดับ Production (Database & Admin Tools)
- ✅ **Volumes:** การสำรองข้อมูลถาวร (ลบตู้ทิ้ง ข้อมูลไม่หาย!)
- ✅ **Networks:** การสร้างวงแลนจำลองข้ามตู้คอนเทนเนอร์ คุยกันด้วยชื่อ Service
- ✅ **Environment Variables:** การซ่อนรหัสผ่านและความลับด้วยไฟล์ `.env`
- ✅ **Multi-Container:** การรัน PostgreSQL คู่กับหน้าเว็บจัดการ Adminer แบบมือโปร

---

## 🚀 วิธีการเริ่มต้นใช้งาน (Getting Started)

1.  **ติดตั้ง Docker ใน Kubuntu:**
    ```bash
    sudo apt update
    sudo apt install docker.io docker-compose-v2
    ```
2.  **เลือกโฟลเดอร์ที่ต้องการศึกษา:**
    เข้าไปในโฟลเดอร์รหัส `01` หรือ `02` และเปิดอ่านไฟล์ `README.md` ข้างใน ซึ่งถูกออกแบบมาให้เป็น Dropdown อ่านง่ายและลงมือทำตามได้ทันทีครับ!

---

## 👨‍🏫 Mentor Note
"การเรียน Docker ที่ดีที่สุด คือการลงมือรันตู้ด้วยตัวเอง 2 โปรเจกต์นี้ถูกกลั่นกรองมาแล้วว่าคือหัวใจสำคัญที่คุณจะได้ใช้ในทุกภาษาโปรแกรมมิ่ง (Node.js, Python, Java) และทุกโปรเจกต์บอท หรือดาต้าเบสที่คุณจะไปลุยต่อในอนาคตครับ"

---
**Repository:** [Docker-NP-ZXD44](https://github.com/ZXD44/Docker-NP-ZXD44)  
**Author:** ZXD44  
**OS Target:** Linux / Kubuntu 🐧🌍
