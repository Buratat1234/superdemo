# วิธีเผยแพร่เว็บด้วย GitHub Pages (ให้ไม่ error)

ไฟล์ในชุดนี้พร้อมอัปขึ้น GitHub Pages ได้ทันที

## โครงสร้างไฟล์ที่ต้องมี
```
/
├─ index.html        # หน้าแรก (ต้องสะกดชื่อแบบนี้เท่านั้นและอยู่ราก repo)
├─ style.css
├─ script.js
└─ .nojekyll         # ป้องกัน Jekyll รบกวนไฟล์ static
```

## ขั้นตอนทำ GitHub Pages
1) สร้างรีโพชื่ออะไรก็ได้ (เช่น `tha-ruea-site`) แล้วอัปโหลดไฟล์ทั้งหมดด้านบนลง branch `main` (หรือ `master`)
2) ไปที่ **Settings → Pages**
3) ที่ **Source** เลือก `Deploy from a branch`
4) เลือก **Branch = main** และ **Folder = /(root)** แล้วกด **Save**
5) รอ 1–3 นาที ระบบจะให้ URL เช่น  
   `https://<username>.github.io/tha-ruea-site/`

> ถ้าตั้งชื่อ repo เป็น `<username>.github.io` (เช่น `buratat.github.io`)  
> URL จะเป็น `https://<username>.github.io/` โดยตรง

## เช็กลิสต์กัน error
- ✅ `index.html` ต้องอยู่โฟลเดอร์รากของ repo (ไม่อยู่ในโฟลเดอร์ย่อย)
- ✅ ชื่อไฟล์ *ตรงตัวพิมพ์เล็ก/ใหญ่* (เช่น `script.js` ต้องลิงก์ `<script src="script.js">`)
- ✅ ลิงก์ CDN ใช้ `https://` ทั้งหมด (Tailwind, Chart.js, unpkg/lucide, YouTube) — ไฟล์นี้ทำไว้ให้แล้ว
- ✅ ถ้าเติมไฟล์/โฟลเดอร์ที่ขึ้นต้นด้วย `_` ให้มีไฟล์ `.nojekyll` (ชุดนี้ใส่ให้แล้ว)
- ✅ หลีกเลี่ยงลิงก์ไฟล์แบบ path ที่ขึ้นต้นด้วย `/` หากไม่ใช่ repo แบบ `<username>.github.io`
- ✅ ถ้าหน้าไม่โหลด icon/สคริปต์ ให้เปิด DevTools → Console ดู error ว่าลิงก์ตกหรือสะกดผิด
- ✅ ถ้าขึ้น 404 ให้เช็กว่า Pages ชี้มาที่ **branch = main** และ **folder = /(root)**
- ✅ หาก iframe YouTube ไม่ขึ้น ให้ลองเปิดบนเบราว์เซอร์ปกติ (บางองค์กรบล็อก) และตรวจว่า URL เป็น `https://www.youtube.com/embed/...`

## วิธีอัปเดต
ทุกครั้งที่ push commit ใหม่ไปยัง `main`, GitHub Pages จะ build ให้อัตโนมัติ (รอ 1–3 นาทีแล้ว refresh หน้า)

## ทิปสำหรับโปรเจ็กต์ SPA
ถ้าในอนาคตมีหน้าเสมือนหลาย route ในฝั่ง front-end แนะนำทำไฟล์ `404.html` ที่ redirect กลับ `index.html`

โชคดีครับ 🎉
