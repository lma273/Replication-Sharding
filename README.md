# Replication-Sharding
/*/ REPLICATION
- Khởi tạo replica set-node 27017 đóng vai trò PRIMARY
<img width="1411" height="1567" alt="Screenshot 2025-11-10 112903" src="https://github.com/user-attachments/assets/58ebd3bb-9779-4755-818e-da016fdb1719" />
- Dữ liệu được sao chép tự động sang node SECONDARY
<img width="1390" height="1446" alt="Screenshot 2025-11-10 112951" src="https://github.com/user-attachments/assets/a037a9e4-ff32-443d-be3e-0b86bc34cf97" />

/*/ SHARDING
- Cấu hình cụm sharded cluster với 2 shard rs1 và rs2
<img width="1403" height="1285" alt="Screenshot 2025-11-10 114123" src="https://github.com/user-attachments/assets/9362a4d2-f413-4b4e-94f5-448a997a8646" />
<img width="2854" height="1560" alt="image" src="https://github.com/user-attachments/assets/22b3c1fc-c59f-4219-8ce7-870746bf52a7" />
- Hiển thị dữ liệu trong collection shopdb.orders qua router 
<img width="2151" height="530" alt="Screenshot 2025-11-10 113913" src="https://github.com/user-attachments/assets/c8338b33-b9be-4aea-aa95-a26b181cf8fc" />
<img width="2182" height="1521" alt="Screenshot 2025-11-10 113939" src="https://github.com/user-attachments/assets/da508ede-512e-46c7-94c3-97a682878001" />
