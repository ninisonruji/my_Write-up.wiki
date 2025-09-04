# Pachinko

<img width="500" height="400" align="left" alt="Screenshot 2025-09-03 220048" src="https://github.com/user-attachments/assets/8234da8b-18e7-4b03-812a-445b414e93fb" />
<br clear="all">

*Description:*
ในโจทย์ Pachinko มี flag อยู่ 2 อัน ให้ส่ง flag แรกที่นี่ และส่ง flag ที่สองในโจทย์ Pachinko Revisited
> History has failed us, but no matter. : เป็นประโยคจากนิยายเรื่อง Pachinko ซึ่งเป็นที่มาของชื่อโจทย์นี้

# Overview
เมื่อกดเริ่ม Launch Instance เรากดเข้าลิ้งที่จะพาไปสู่หน้าเว็บ NAND Simulator โอเค เรามาต่อ *Node input* กับ *Node Output* กันเล่น ๆ

<img width="500" height="300" align="letf" alt="Screenshot 2025-09-03 220107" src="https://github.com/user-attachments/assets/a44b9bfc-a32d-44ce-809c-a9b857051b6a" />
<br clear="all">

Input Node ประกอบด้วยหมายเลข 5 6 7 8 ซึ่ง สามารถเชื่อมเข้ากันเองได้ แต่ Output Node ไม่สามารถเชื่อมกันเองได้

<img width="735" height="171" alt="Screenshot 2025-09-03 224635" src="https://github.com/user-attachments/assets/0bc2665c-7476-41c7-ac96-0314db05cb02" />

<img width="735" height="171" alt="Screenshot 2025-09-03 220304" src="https://github.com/user-attachments/assets/068978c1-8194-4926-b17f-e0e72e9836c5" />
<br clear="all">

เหมือนว่าเราต้องเชื่อม Input Node และ Output Node ให้ถูก Circuit หรืออะไรสักอย่าง เพื่อให้ได้ flag (ง่ายไปไหมนะ)

# มาทำความรู้จักกับ NAND Gate กัน
การทำงาน NAND Gate ทำความเข้าใจได้ง่าย ๆ จาก Truth Table ที่แสดง Output ที่เป็นไปได้ทั้งหมดจากค่า Input ที่แตกต่างกัน
ตารางนี้เป็น NAND  Gate แบบ 2 Input
|InputA								|InputB	|Output											|
|----------------|-------------------------------|-----------------------------|
|0						|0           |1			|
|0						|1			|1			|
|1						|0			|1			|
|1						|1			|0			|


จากตารางเราจะเห็นว่า Output เป็น 0 แค่กรณีเดียวเท่านั้น คือ เมื่อทั้ง A และ B เป็น 1

ณ ตอนนั้นความคิดผมก็คือโจทย์นี้น่าจะเป็นแนว Logic puzzle ที่ให้ Circuit design เพื่อให้ได้ flag (ดูท่าแล้วน่าใช้เวลางมอยู่นาน)


# รู้พิกัดด
ตามธรรมเนียมสาย Hacking อย่างเรา ๆ เมื่อได้โจทย์ที่พาเข้าเว็บอะไรสักอย่างแล้ว มักจะซนทดลองกดนั่นกดนี่ไปทั่ว
<img width="600" height="400" alt="Screenshot 2025-09-03 230633" src="https://github.com/user-attachments/assets/b650c539-b289-46e9-b976-d2fc43cba60d" />
<img width="500" height="400" alt="Screenshot 2025-09-03 230714" src="https://github.com/user-attachments/assets/2fa4e91a-1612-4c95-9859-beaa25b9e687" />
<br clear="all">

เหมือนว่าเราจะต่ออะไรผิดไป

แต่เอ๊ะ นี่ลองกด submit รัว ๆ แอบเห็นอะไรแว๊บ ๆ ไหนลองเช็ค Response หน่อย เราเข้าไปเช็คใน Network -> Response

<img width="500" align="left" alt="Screenshot 2025-09-03 231916" src="https://github.com/user-attachments/assets/229d2084-037e-4d1e-9994-abd00d06e3ea" />
<img width="500" alt="Screenshot 2025-09-03 232002" src="https://github.com/user-attachments/assets/a4b6b0ea-2129-4eb9-a7e0-b1a9c9625d9c" />
<br clear="all">
อ่าว อยู่นี่เอง เจอแล้ว ผ่านด่านนี้คั้บบ


>ในทีนี้ทำเพียงแค่โจทย์ Pachinko เพียงเท่านั้น ส่วนโจทย์ Pachinko Revisited เป็นระดับ Hard
หวังว่าจะมีโอกาสเป็หนึ่งใน 48 คนนั้น แต่ขอเวลาไปอัพ skill ก่อนนน

<img width="500" align="left" alt="Screenshot 2025-09-03 222817" src="https://github.com/user-attachments/assets/90f6ab6e-e0b5-44dd-912b-65641b3332ce" />