# รายงานแบบฝึกหัด Socket API & Docker (Assignment 1 & 2)

**ข้อมูลผู้จัดทำ**
* ชื่อ-นามสกุล: นายเสฎฐวุฒิ น้อยนอนเมือง
* รหัสนักศึกษา: 6714951020
* กลุ่ม/เซคชัน: 1

---

## 🛠️ แบบฝึกหัดที่ 1: ระบบ Chat ด้วย Docker (2 Clients & 1 Server)

### คำอธิบายการทำงาน
ระบบแชทนี้ประยุกต์ใช้ Socket API แบบ TCP ในการส่งข้อมูลระหว่าง Client 2 ตัว ผ่าน Server กลาง โดยรันอยู่ในรูปแบบของ Docker Multi-container และใช้ Docker Compose ในการจัดการ

### ขั้นตอนการเริ่มทำงาน (How to run)
1. เปิด Terminal และเข้าไปที่โฟลเดอร์แบบฝึกหัดที่ 1:
   ```bash
   cd exercise-1
สั่งรันคอนเทนเนอร์ทั้งหมดผ่าน Docker Compose:
docker-compose up --build
การเข้าใช้งาน Client:
เปิด Terminal ใหม่เพื่อเข้าคอนเทนเนอร์ Client 1:
docker exec -it chat_client1 python client.py
เปิด Terminal ใหม่เพื่อเข้าคอนเทนเนอร์ Client 2:
docker exec -it chat_client2 python client.py

<img width="1917" height="1077" alt="Screenshot 2026-11-27 125409" src="https://github.com/user-attachments/assets/9e20bac6-150e-4b1d-acc6-841de8a295db" />

<img width="1916" height="1078" alt="Screenshot 2026-11-27 125425" src="https://github.com/user-attachments/assets/3cbcbc82-12ca-4838-824c-4ae3795a8be0" />

<img width="1917" height="1077" alt="Screenshot 2026-11-27 125432" src="https://github.com/user-attachments/assets/99cab83d-2340-4686-a0d1-04b7573cde8f" />





🌐 แบบฝึกหัดที่ 2: เว็บแอปพลิเคชัน Flask และ Socket Server
คำอธิบายการทำงาน
แอปพลิเคชันหน้าเว็บพัฒนาด้วย Flask รับข้อความผ่านการกดส่งฟอร์ม (POST Method) จากนั้น Flask จะทำหน้าที่เป็น Client ส่งข้อความนั้นต่อไปยัง Socket Server เพื่อทำการสะท้อนข้อมูลกลับ (Echo) และแสดงผลบนหน้าเว็บ

ขั้นตอนการเริ่มทำงาน (How to run)
เปิด Terminal และเข้าไปที่โฟลเดอร์แบบฝึกหัดที่ 2:
cd exercise-2
สั่งรัน Docker Compose:
docker-compose up --build
เปิดเว็บเบราว์เซอร์ไปที่ลิงก์: http://localhost:5000 เพื่อทำการทดสอบส่งข้อความ
🧹 วิธีการหยุดการทำงานและเคลียร์ Resources (สำหรับทั้งสองแบบฝึกหัด)
ใช้คำสั่งนี้ในโฟลเดอร์ที่มีไฟล์ docker-compose.yml:

docker-compose down

<img width="1917" height="1078" alt="Screenshot 2026-11-27 130727" src="https://github.com/user-attachments/assets/235b7de6-33e6-4365-991b-df38490f35ec" />

<img width="1917" height="1078" alt="Screenshot 2026-11-27 130747" src="https://github.com/user-attachments/assets/ed0a060d-a619-45e8-99fc-3dbc98fb72a0" />

<img width="1917" height="1077" alt="Screenshot 2026-11-27 130831" src="https://github.com/user-attachments/assets/52f5c329-e11e-455a-ab9a-e9dfe342d21c" />



