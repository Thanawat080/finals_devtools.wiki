# Flow : การจองวัคซีน
`เป็นfeature สำหรับการจอง วัคซีน `
* ### User flow
  ![image](https://www.img.in.th/images/a824cb25992a600243b83aa491c6effd.png)
* ### UI flow
## หน้าจองวัคซีน
 ![image1](https://www.img.in.th/images/3c66a473d6bf62da1ee015bd4830afd7.png)

## หน้ายืนยันจองวัคซีน
 ![image2](https://www.img.in.th/images/79c6de94591e5431b0adb366d3d34b86.png)
* ### Acceptance test
 | case no | case name | case description |input : คำนำหน้าชื่อ| input : ชื่อ| input : นามสกุล| input : บัตรประจำตัว|input : เลขบัตร|input : วัน/เดือน/ปีเกิด|input : ที่อยู่|input : จังหวัด|input : อำเภอ|input : ตำบล|input : หมายเลขติดต่อ|expected result |
   | ---------------- | ------------- | ------------- | ------------------| ------------- | ------------- |  ------------- |------------- |------------- |------------- |------------- |------------- |------------- |------------- |------------- |
   | 1  | ลงทะเบียนสำเร็จ  | ลงทะเบียนสำเร็จ|นาย|ธนวัฒน์|เนื่องรัศมี|บัตรประจำตัวประชาชน|1103857854875|22/08/2543|21 หมู่1|สมุทรปราการ|เมือง|สำโรงเหนือ|0876052422|โชว์หน้ายืนยการจองวัคซีน|
  | 2  | ลงทะเบียนไม่สำเร็จ  | กรอกข้อมูลไม่ครบทุกช่อง||ธนวัฒน์|เนื่องรัศมี|บัตรประจำตัวประชาชน||22/08/2543||สมุทรปราการ|เมือง|สำโรงเหนือ||โชว์ message ว่า ให้กรอกข้อมูลให้ครบ|

## Technical
### frontend
![3](https://www.img.in.th/images/ad84e9cf712490eaa924b630918b42e5.png)
### พัฒนาโดยใช้ vue
   ### home.js (หน้า ที่เอาไว้กรอกข้อมูลของผู้ใช้)
        หน้า home เอาไว้กรอกข้อมูลผู้ใช้ที่จะทำการลงทะเบียนจองวัคซีน
   ### info.js (หน้ารายละเอียดข้อมูลผู้ใช้)
       หน้าที่เอาไว้ให้ผู้ใช้ดูว่ากรอกข้อมูลอะไรมาจากหน้า home
### ทำการ test โดยใช้ jest และ cypress
### ทำการ deploy โดยใช้ docker

### backendend
![4](https://sv1.picz.in.th/images/2022/05/10/Ht3WDR.png)

## add information api
 > เป็นapiสำหรับเเพิ่มinformation ของผู้ที่มาจองวัคซีน
  * endpoint = /information
  * request METHOD = post
  * พัฒนาโดยใช้ node.js

## get information api
 > เป็นapiสำหรับเรียกข้อมูลของผู้ที่กดลงทะเบียนมาดู
  * endpoint = /information/:id
  * request METHOD = get
  * response = json
  * พัฒนาโดยใช้ node.js

  ### DATABASE
  * ใช้ mongoDB ในการเก็บข้อมูล
  * document ที่ใช้ในflowนี้มี 1 document คือ user document

 ` ตัวอย่าง user document `
   ```javascript

{
  "_id": {
    "$oid": "627a1dc739acbda5c58bae93"
  },
  "prefix": "นาย",
  "fname": "ธนวัมน์",
  "lname": "เนื่แองรศมี",
  "type_card": "บัตรประจำตัวประชาชน",
  "card": "1102785945",
  "day": "3",
  "mount": "เมษายน",
  "year": "2469",
  "address": "21 หมู่1",
  "phone": "087605442",
  "dis": "สมุทรปราการ",
  "dis1": "เมือง",
  "dis2": "สำโรงเนหือ",
  "__v": 0
}
```