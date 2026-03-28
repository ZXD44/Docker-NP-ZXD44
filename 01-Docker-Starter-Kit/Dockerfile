# ใช้ Nginx เวอร์ชันเล็กสุด (Alpine Linux) เพื่อให้เบาและโหลดเร็ว
FROM nginx:alpine

# ก๊อปปี้ไฟล์หน้าเว็บ index.html ของเรา ไปทับไฟล์หน้าหลักเดิมของ Nginx
COPY index.html /usr/share/nginx/html/

# เปิดสวิตช์บอกว่า Container นี้จะให้บริการผ่านช่องทางไหน (พอร์ต 80)
EXPOSE 80
