# design-handoff

Share Design Handoff to Developer

Skill สำหรับ Claude ที่ช่วยเขียนเอกสาร Design Handoff ภาษาไทยจาก Figma และ Design System ของทีม มี Design Spec และ Acceptance Criteria ครบทุกหน้าจอ เพื่อให้ Dev พัฒนาและทดสอบต่อได้

## ทำอะไรได้บ้าง

- อ่านหน้าจอจากลิงก์ Section ใน Figma, รูปภาพ (.png, .jpg) หรือ .pdf
- เขียน Developer UI Spec แยกทีละหน้าจอ: การจัดวาง องค์ประกอบ สี สถานะ และพฤติกรรมการใช้งาน
- เขียน Acceptance Criteria ที่ตรวจได้ว่าผ่านหรือไม่ผ่าน พร้อมเลขข้อ เช่น AC-1.1
- ใช้ชื่อ Component และ Token ตาม Design System ของทีม
- แสดงจุดที่แบบต่างจาก Design System ให้ผู้ออกแบบเลือกเอง
- รวมคำถามที่ต้องตอบก่อนเริ่มพัฒนา

Skill นี้ไม่ได้แปลงแบบเป็นโค้ด และไม่ได้ให้ความเห็นเรื่องการออกแบบ ถ้าต้องการสรุป requirement จากแผนก ให้ใช้ [dept-requirement-summary](https://github.com/rujee0625/dept-requirement-summary)

## วิธีติดตั้ง

1. กดปุ่ม **Code** ในหน้านี้ แล้วเลือก **Download ZIP**
2. แตกไฟล์ ZIP แล้วเปลี่ยนชื่อโฟลเดอร์จาก `design-handoff-main` เป็น `design-handoff` เพราะชื่อโฟลเดอร์ต้องตรงกับชื่อ skill
3. บีบอัดโฟลเดอร์นั้นเป็นไฟล์ ZIP อีกครั้ง
4. เปิด [claude.ai/plugins](https://claude.ai/plugins) กด **Add** เลือก **Upload plugin** แล้วอัปโหลดไฟล์ ZIP

ต้องเปิด **Code execution and file creation** ใน Settings > Capabilities ของ Claude ก่อน (บางบัญชีใช้ชื่อว่า **Create and edit files**)

ถ้าจะใช้ลิงก์ Figma ต้องเชื่อมต่อ Figma กับ Claude ด้วยบัญชีที่เปิดไฟล์นั้นได้

การแก้ไฟล์ใน GitHub ไม่ได้อัปเดต skill ใน Claude ให้อัตโนมัติ ถ้ามีเวอร์ชันใหม่ต้องอัปโหลดอีกครั้ง

## สิ่งที่ต้องเตรียม

| ข้อมูล | จำเป็นไหม | ใช้แบบไหนได้ |
| --- | --- | --- |
| หน้าจอ | จำเป็น | ลิงก์ Section ใน Figma ที่มี `node-id`, รูปภาพ หรือ PDF |
| Design System | จำเป็น | `DESIGN.md`, ลิงก์ Figma, PDF, รูปภาพ, เอกสารอื่น หรือไฟล์ Token |
| โน้ต, requirement, กฎทางธุรกิจ | ไม่บังคับ | ข้อความหรือไฟล์ |

- **ลิงก์ Figma:** เลือก Section ใน Figma ก่อน แล้วค่อยคัดลอกลิงก์ของ Section นั้น
- **Design System:** ไม่ได้รวมอยู่ใน repository นี้ ต้องแนบของทีมเองทุกครั้ง ถ้าไม่มี ให้บอก Claude ว่าให้ทำต่อโดยไม่ใช้

## วิธีใช้

ส่งข้อมูลให้ Claude แล้วพิมพ์ว่า "ทำ design handoff ให้หน่อย" หรือเรียก `/design-handoff`

### ตัวอย่าง

```text
[ลิงก์ Section ใน Figma]
Design System: [ลิงก์ หรือไฟล์ที่แนบ]
ทำ design handoff ให้หน่อย
Note: ใบเบิกที่อนุมัติแล้วแก้ไม่ได้
```

ดูผลลัพธ์เต็มได้ที่ [ตัวอย่างสองหน้าจอ](examples/two-screens.md) (รายละเอียดสมมติ)

## ข้อควรรู้

- **(รอยืนยัน)** หมายถึงสิ่งที่ Claude ตีความจากแบบ ผู้ออกแบบต้องตรวจก่อนส่งให้ Dev
- 🔴 หมายถึงคำถามที่ต้องตอบก่อนเริ่มพัฒนา
- Claude ไม่กะขนาดหรือสีเอง ถ้าใช้รูปภาพแทนลิงก์ Figma ค่าที่วัดไม่ได้จะไม่อยู่ในเอกสาร
- ถ้ามีมากกว่า 8 หน้าจอ Claude จะถามก่อนว่าให้ทำหน้าจอไหนก่อน
- Figma จำกัดจำนวนครั้งที่อ่านไฟล์ตามประเภท Seat ถ้าครบแล้วให้ส่งเป็น PNG หรือ PDF แทน
- Claude ไม่แก้แบบใน Figma และเขียนลง Figma หรือ Notion เฉพาะเมื่อขอ
- ยังไม่ได้ทดสอบกับ Section จริงใน Figma ที่มีหลายหน้าจอเต็ม

## ไฟล์ในโปรเจกต์

| ไฟล์ | ใช้ทำอะไร |
| --- | --- |
| [SKILL.md](SKILL.md) | คำสั่งหลักและขั้นตอนการทำงาน |
| [references/reading-figma.md](references/reading-figma.md) | วิธีอ่าน Figma และข้อจำกัดจำนวนครั้ง |
| [references/spec-rules.md](references/spec-rules.md) | กฎการเขียน Spec, Acceptance Criteria และคำถาม |
| [assets/output-template.md](assets/output-template.md) | รูปแบบของเอกสาร Handoff |
| [examples/two-screens.md](examples/two-screens.md) | ตัวอย่างข้อมูลที่ส่งและผลลัพธ์ |
