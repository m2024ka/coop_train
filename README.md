# coop_train
โครงการ อบรมปฐมนิเทศ สำหรับสมาชิกสหกรณ์ออมทรัพย์โรงพยาบาลมหาราชนครราชสีมาจำกัด 2570

## การใช้งาน

ไฟล์หลักของเว็บคือ `index.html` เปิดผ่านเว็บเซิร์ฟเวอร์หรือ GitHub Pages ได้ทันที

1. วางไฟล์ `loan_2570.pdf` ไว้ที่โฟลเดอร์รากของ repository ร่วมกับ `index.html`
2. หากมีโลโก้ ให้ตั้งชื่อไฟล์เป็น `logo.png` และวางที่โฟลเดอร์รากเช่นกัน หากไม่มีโลโก้ระบบจะใช้ตราอักษรชั่วคราวอัตโนมัติ
3. Commit และ push ไปยัง branch `main`
4. ใน GitHub เปิด **Settings > Pages > Build and deployment**
5. เลือก **Deploy from a branch**, เลือก branch `main` และโฟลเดอร์ `/ (root)` แล้วกด Save
6. เข้าใช้งานจาก URL `https://<username>.github.io/<repository-name>/`

## เชื่อมต่อ Google Sheets

ระบบเตรียมตัวเชื่อมสำหรับส่งผลทั้งผู้ผ่านและผู้ไม่ผ่านไปบันทึกใน Google Sheetsไว้ในฟังก์ชัน `submitToGoogleSheets()` ของ `index.html` แต่ปิดใช้งานเริ่มต้นด้วย `GOOGLE_SHEETS_WEBHOOK_URL = ""`

1. สร้าง Google Sheet และเพิ่มหัวตาราง เช่น `วันที่เวลา`, `ชื่อ`, `รหัสพนักงาน`, `หน่วยงาน`, `เบอร์โทร`, `คะแนน`, `เปอร์เซ็นต์`, `สถานะ`, `รหัสใบรับรอง`
2. ใน Google Sheets เปิด **Extensions > Apps Script**
3. ใส่ Web App ตามตัวอย่างด้านล่างและ Deploy แบบ **Execute as: Me**, **Who has access: Anyone**
4. นำ Web App URL มาใส่ในตัวแปร `GOOGLE_SHEETS_WEBHOOK_URL`

```javascript
function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);
  sheet.appendRow([
    data.datetime,
    data.name,
    data.employeeId,
    data.department,
    data.phone,
    data.score,
    data.percent,
    data.status,
    data.certificateCode
  ]);
  return ContentService.createTextOutput("OK");
}
```
