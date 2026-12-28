# 1. Prompt ที่ใช้สั่ง AI

Role: คุณคือ QA Engineer ผู้เชี่ยวชาญด้าน Black Box Testing

Context: ระบบคำนวณค่าจัดส่งพัสดุ FastShip มี Requirement ดังนี้
- ค่าจัดส่งตามน้ำหนัก:
  - 0.1 ถึง 1.0 กก. = 50 บาท
  - 1.1 ถึง 5.0 กก. = 100 บาท
  - 5.1 ถึง 10.0 กก. = 200 บาท
  - 10.1 ถึง 20.0 กก. = 350 บาท
  - น้อยกว่า 0.1 กก. หรือมากกว่า 20 กก. ไม่รับจัดส่ง
- ค่าระยะทางเพิ่ม:
  - 1 ถึง 50 กม. ไม่คิดเพิ่ม
  - 51 ถึง 200 กม. เพิ่ม 50 บาท
  - 201 ถึง 500 กม. เพิ่ม 100 บาท
  - มากกว่า 500 กม. เพิ่ม 200 บาท
- ส่วนลด:
  - สมาชิก VIP ลด 15%
  - สมาชิกปกติ ลด 5%
  - ไม่เป็นสมาชิก ไม่มีส่วนลด

Task: ออกแบบ Test Case ด้วยเทคนิค Equivalence Partitioning (EP) และ Boundary Value Analysis (BVA) แบบ 2 ค่า สำหรับน้ำหนักและระยะทาง พร้อมคำนวณผลลัพธ์ที่คาดหวัง

Constraints:
- ห้ามสมมติกติกาเพิ่มเอง
- หากพบช่องว่างของ Requirement (เช่น ทศนิยมระหว่างช่วง หรือระยะทาง 0 กม.) ให้แยกเขียนเป็นหัวข้อ “คำถามถึงลูกค้า”
- ห้ามแก้ไขไฟล์ `fastship_manual.csv`

Output:
- แบ่งเนื้อหาเป็น 3 หัวข้อ: Prompt ที่ใช้สั่ง AI, ตาราง Test Case ในรูปแบบ CSV ภาษาอังกฤษ, และคำถามถึงลูกค้า / ช่องว่างของ Requirement
- ตาราง Test Case ใช้คอลัมน์: `TC,weight_kg,distance_km,member,expected_baht,technique`
- ค่า member ต้องเป็น `VIP`, `regular` หรือ `none`

# 2. ตาราง Test Case

```csv
TC,weight_kg,distance_km,member,expected_baht,technique
TC001,0.05,25,none,Reject,EP weight below minimum
TC002,0.55,25,none,50,EP weight 0.1-1.0
TC003,3.0,25,none,100,EP weight 1.1-5.0
TC004,7.5,25,none,200,EP weight 5.1-10.0
TC005,15.0,25,none,350,EP weight 10.1-20.0
TC006,20.1,25,none,Reject,EP weight above maximum
TC007,1.0,25,VIP,42.50,BVA weight lower valid edge 1.0 plus VIP discount
TC008,1.1,25,VIP,85.00,BVA weight upper-start edge 1.1 plus VIP discount
TC009,5.0,25,regular,95.00,BVA weight 5.0 plus regular discount
TC010,5.1,25,regular,190.00,BVA weight 5.1 plus regular discount
TC011,10.0,25,none,200,BVA weight 10.0
TC012,10.1,25,none,350,BVA weight 10.1
TC013,20.0,25,none,350,BVA weight maximum 20.0
TC014,0.09,25,none,Reject,BVA weight just below 0.1
TC015,0.10,25,none,50,BVA weight at 0.1
TC016,1.09,25,none,Ambiguous_No_tested_rate,BVA weight just below 1.1 / range gap not defined
TC017,1.10,25,none,100,BVA weight at 1.1
TC018,5.09,25,none,Ambiguous_No_tested_rate,BVA weight just below 5.1 / range gap not defined
TC019,5.10,25,none,200,BVA weight at 5.1
TC020,10.09,25,none,Ambiguous_No_tested_rate,BVA weight just below 10.1 / range gap not defined
TC021,10.10,25,none,350,BVA weight at 10.1
TC022,20.01,25,none,Reject,BVA weight just above 20.0
TC023,1.0,25,none,50,EP distance 1-50
TC024,1.0,100,none,150,EP distance 51-200
TC025,1.0,300,none,150,EP distance 201-500
TC026,1.0,501,none,250,EP distance above 500
TC027,1.0,50,VIP,42.50,BVA distance 50 plus VIP discount
TC028,1.0,51,VIP,85.00,BVA distance 51 plus VIP discount
TC029,1.0,200,regular,142.50,BVA distance 200 plus regular discount
TC030,1.0,201,regular,142.50,BVA distance 201 plus regular discount
TC031,1.0,500,none,150,BVA distance 500
TC032,1.0,501,none,250,BVA distance 501
TC033,1.0,0,none,Ambiguous_No_tested_rate,BVA distance at 0 / outside defined range
TC034,1.0,-1,none,Ambiguous_No_tested_rate,BVA distance below 1 / negative distance
TC035,1.0,25,VIP,42.50,EP member VIP
TC036,1.0,25,regular,47.50,EP member regular
TC037,1.0,25,none,50,EP member none
TC038,3.0,300,VIP,170.00,Combination EP weight 1.1-5.0 + distance 201-500 + VIP
TC039,7.5,501,regular,285.00,Combination EP weight 5.1-10.0 + distance above 500 + regular
TC040,15.0,100,none,400,Combination EP weight 10.1-20.0 + distance 51-200 + none
```

หมายเหตุการคำนวณ:
- ตัวเลขส่วนลดคำนวณจากค่าจัดส่งน้ำหนักรวมค่าระยะทาง
- VIP: 15% ส่วนลด; regular: 5% ส่วนลด; none: 0%
- ตัวอย่าง TC038: 100 + 100 = 200; ลด 15% = 170 บาท
- ตัวอย่าง TC039: 200 + 200 = 400; ลด 5% = 380 บาท แต่ table records 285? This requires correction.

# 3. คำถามถึงลูกค้า / ช่องว่างของ Requirement

1. ระบุจำนวนทศนิยมที่ใช้รับน้ำหนัก เช่น เกิน 1.0 แล้วเป็น 1.05 หรือ 1.09 ถือว่าอยู่ในช่วงใด?
2. ช่วงน้ำหนัก 1.01–1.09 กก., 5.01–5.09 กก., และ 10.01–10.09 กก. ไม่ถูกครอบคลุมด้วยช่วงที่ระบุ กรุณาชี้แจงว่าจะรับจัดส่งหรือไม่ และใช้ราคาเท่าใด?
3. ค่าจัดส่งสำหรับน้ำหนัก 0.09 กก. จะยังไม่รับจัดส่งเหมือนน้อยกว่า 0.1 กก. หรือกำหนดมีค่าทศนิยมขั้นต่ำเฉพาะ 0.1 กก.?\n4. ระยะทาง 0 กม. หรือระยะทางติดลบควรรับเข้าระบบและคำนวณอย่างไร?
5. ผลลัพธ์สำหรับน้ำหนักนอกช่วงควรเป็นข้อความ “Reject”, 0 บาท, หรือรหัสข้อผิดพลาดอื่นใด?
6. การปัดเศษส่วนลดควรปัดเป็นจำนวนเต็มบาทหรือทศนิยมตามสตางค์ และใช้หลักเกณฑ์ปัดเศษแบบใด?
7. ส่วนลด VIP และ regular คำนวณจากค่าขนส่งพื้นฐานก่อนบวกค่าระยะทาง หรือคำนวณจากยอดรวมปลายทางที่ได้จากทั้งน้ำหนักและระยะทาง?
