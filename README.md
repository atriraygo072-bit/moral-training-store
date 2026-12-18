# คลังชุดอบรมคุณธรรม จริยธรรม

หน้าเว็บเลือกชุดอบรมตามกลุ่มผู้เข้าอบรม 5 ระดับ ใช้เปิดผ่าน GitHub Pages

## เพิ่มลิงก์สไลด์และเพลงยูทูป

แก้ไฟล์ `links.json` บน GitHub (ปุ่มรูปดินสอ) แล้วกด Commit ตัวอย่างหนึ่งรายการ:

```json
[
  {
    "kind": "slide",
    "theme": "gratitude",
    "lv": "p2",
    "title": "สไลด์กตัญญู ป.4-6",
    "url": "https://docs.google.com/presentation/d/รหัสไฟล์/edit"
  }
]
```

- `kind`: `slide` (สไลด์) หรือ `song` (เพลงและวิดีโอ)
- `theme`: `gratitude` `honesty` `kindness` `mindful` `diligence` `service` `media` `vices` หรือ `all`
- `lv`: `p1` ประถมต้น, `p2` ประถมปลาย, `m1` มัธยมต้น, `m2` มัธยมปลาย, `ad` ผู้ใหญ่ หรือ `all`
- `url`: ต้องขึ้นต้นด้วย `https://` และตั้งการแชร์เป็นให้ทุกคนที่มีลิงก์ดูได้
