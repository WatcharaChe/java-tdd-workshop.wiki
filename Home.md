# เรียนการใช้ Java ผ่าน Command
## ตรวจสอบเวอร์ชันของ java ด้วย command line
กดปุุ่ม windows พิมพ์ cmd เปิด Command Prompt
พิมพ์คำสั่ง
java -version
ถ้าขึ้น 
'java' is not recognized as an internal or external command,
operable program or batch file.
แสดงว่ายังไม่ได้ลง JAVA ให้โหลดที่เว็บ http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html 
Update 7/19/2017
โหลด jdk-8u141-windows-x64.exe มาติดตั้ง
จากนั้นพิมพ์ java -version
ต้องขึ้นประมาณนี้
java version "1.8.0_141"
Java(TM) SE Runtime Environment (build 1.8.0_141-b15)
Java HotSpot(TM) 64-Bit Server VM (build 25.141-b15, mixed mode)
## ตรวจสอบ javac (Java compiler) ด้วยคำสั่ง

javac -version

ถ้าขึ้น
'javac' is not recognized as an internal or external command,
operable program or batch file.
ต้องระบุที่อยู่ sdk ด้วย 2 คำสั่ง คือ
1.Set java home path
set JAVA_HOME=ที่อยู่ของไฟล์ JDK ของ JAVA
ปกติอยู่ที่ C:\Program Files\Java\jdk1.8.0_141
พิมพ์
set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_141
2.Put this path into system 
set PATH=.;%JAVA_HOME%\bin;%PATH%
ถ้าปิด Command Prompt ต้อง set ใหม่

แล้วลองพิมพ์
javac -version
ต้องขึ้นประมาณนี้
javac 1.8.0_141

เมื่อทุกอย่างพร้อมแล้วก็เริ่มเขียน code ใน command



----------------------------------------
# เรียนการใช้ GitHub
เข้าไปที่เว็บ https://github.com/up1/java-tdd-workshop/ (ต้องล็อคอิน GITHUB ก่อน)
จากนั้นกดปุ่ม Fork ด้านมุมบนขวา (update 7/19/2017)
เพื่อดึง code มาที่ github ของเรา
จากนั้นไปที่  Repository ของ java-tdd-workshop ที่ fork มาเมื่อกี้ (https://github.com/WatcharaChe/java-tdd-workshop)
กดปุ่ม Clone or Download สีเขียวๆ จากนั้น copy url มา (https://github.com/WatcharaChe/java-tdd-workshop.git)
จากนั้นเปิด git bash ขึ้นมา (ถ้ายังไม่มีให้โหลดมาติดตั้งที่เครื่อง โดยไปที่เว็บ https://git-scm.com/downloads) update 7/19/2017
ให้ Change directory ไปที่ folder ที่เราจะเก็บตัว Project ไว้ โดยใช้คำสั่ง cd อะไรก็ว่าไป
จากนั้นพิมพ์ git clone url ในที่นี้คือ https://github.com/WatcharaChe/java-tdd-workshop.git จะพิมพ์คำสั่งเป็น
git clone https://github.com/WatcharaChe/java-tdd-workshop.git
รอดาวน์โหลด code จนเสร็จ
เราจะได้ Project ที่เชื่อมกับ Github มาไว้ในเครื่องเราซึ่งในที่นี้มี 4 project คือ (fizzbuzz, range, prime_factor, format_phone_number)
จากนั้นให้เราแก้ CODE ให้ผ่าน Test 1 แล้วเช็คสถานนะโดยใช้คำสั่ง
git status
จะขึ้นตัวอักษรสีแดงแบบนี้
modified:   fizzbuzz/src/main/java/FizzBuzz.java
modified:   fizzbuzz/src/test/java/FizzBuzzTest.java
จากนั้นให้เราพิมพ์คำสั่ง git add . (.คือ ไฟล์ทั้งหมด น่าจะพิมพ์ -A ได้เหมือนกัน)
แล้วพิมพ์คำสั่ง git status เช็คสถานะอีกครั้ง
จะขึ้นตัวอักษรสีเขียวแบบนี้
modified:   fizzbuzz/src/main/java/FizzBuzz.java
modified:   fizzbuzz/src/test/java/FizzBuzzTest.java
จากนั้น พิมพ์คำสั่ง 
git commit -m "แก้ไข case ที่ 1 ..." เหมือนกับการ Snapshot code เวลานี้ลงไว้ใน Local (เครื่องของเรา) เพื่อเราสามารถย้อนกลับมาจุดนี้ได้
-m คือ Message **** ต้องใส่เพื่อบอกว่าเราแก้อะไรบ้าง สำคัญมาก*****
จากนั้นพิมพ์คำสั่ง
git push origin master เพื่ออัพโหลด code ขึ้น GITHUB (ตรงคำว่า master เป็น branch เริ่มแรก ถ้าตอนสร้างโปรเจคครั้งแรกจะเป็น master แต่ถ้าทำงานไปเยอะๆ มีการแตก branch การ push สำคัญมากต้องดูให้ดี)

--------------------------------------------
### ส่งการบ้าน Fizzbuzz จากเดิมที่มี 14 commit ต้องทำเพิ่ม ให้ได้ 14 + 14 = 28 commit เพราะว่าเราจะ commit ทุกครั้งที่ทำ TEST CASE ผ่าน (มี 14 TEST CASE)
