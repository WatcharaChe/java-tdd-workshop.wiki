# เรียนการใช้ Java ผ่าน Command
ตรวจสอบเวอร์ชันของ java ด้วย command line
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
ตรวจสอบ javac (Java compiler) ด้วยคำสั่ง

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



