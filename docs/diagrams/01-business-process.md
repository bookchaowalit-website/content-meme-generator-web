# 01 — Business process (As-Is / To-Be)

content-meme-generator-web (meme-generator.bookchaowalit.com) คือเดโมทำงานในเบราว์เซอร์ล้วน: ผู้เยี่ยมชมพิมพ์ caption บน/ล่าง เลือกสีหมึก หรือสลับ preset ทับภาพ SVG ภาพเดียว แล้วดาวน์โหลดเป็น PNG; ไม่มีการเก็บข้อมูล บัญชี หรือ backend นอกจาก MCP endpoint ที่คืน preset

Last reviewed: 2026-11-28 · commit `c624614`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  AUTHOR["owner/AI แก้โค้ด"] --> CI["CI: lint, typecheck, tests, build, security scan"]
  CI --> DEPLOY["Vercel production (CLI; push main ไม่ deploy [ต้องยืนยัน])"]
  VISITOR["ผู้เยี่ยมชม"] --> PAGE["หน้า / (client component)"]
  DEPLOY --> PAGE
  PAGE --> EDIT["พิมพ์ caption บน/ล่าง (จำกัด 140 ตัวอักษร) + เลือกสีหมึก"]
  PAGE --> SHUF["Shuffle preset (3 ชุดใน lib/meme.ts)"]
  EDIT --> SIZE["captionSize ปรับขนาดให้พอดี, ยาวเกินจะขึ้นบรรทัดใหม่"]
  SHUF --> SIZE
  SIZE --> DL["Download PNG"]
  DL --> RENDER["renderPng: วาด SVG + caption ลง canvas 1600x900"]
  RENDER -->|สำเร็จ| FILE["เบราว์เซอร์บันทึก meme-....png"]
  RENDER -->|"canvas/encode ล้ม"| MSG["ข้อความ: เบราว์เซอร์สร้าง PNG ไม่ได้ ให้ screenshot แทน"]
  PAGE -->|error| SENTRY["Sentry (ถ้ามี DSN, ตัดข้อมูลส่วนตัว)"]
  CLIENT["MCP client"] --> MCP["POST /api/mcp: get_presets"]
  MCP -->|"method/tool ไม่รู้จัก หรือ JSON ผิด"| ERR["JSON-RPC error, 400"]
```

Sources: `app/page.tsx`, `lib/meme.ts`, `lib/export.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

หมายเหตุ: `README.md` และ `PRODUCT.md` ยังเขียนว่าไม่มี export/download PNG แต่โค้ดมีปุ่ม Download PNG (`app/page.tsx`, `lib/export.ts`); ข้อความ "Saved ... (1600 × 900)" อยู่ในหน้า. `PRODUCT.md` ระบุว่า Vercel Git link ชี้รีโปเก่า ไม่ deploy จาก push main: สถานะปัจจุบัน [ต้องยืนยัน]

## To-Be

ไม่มี To-Be ที่เขียนไว้ (`PRODUCT.md` ระบุเฉพาะข้อจำกัดที่ทราบ ไม่มีเป้าหมายใหม่)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ของกระบวนการ → owner กำหนดว่าจะเพิ่มความสามารถ (template, upload, share) หรือคงเป็นเดโม | decide | owner | ไม่มีใน `PRODUCT.md` / `specs/` |
| G2 | README/PRODUCT ว่าไม่มี export แต่โค้ดมี Download PNG → เอกสารตรงกับโค้ด | todo | claude | `app/page.tsx`, `lib/export.ts` เทียบ `README.md` §What it does not do |
| G3 | push main ไม่ deploy (Vercel Git link ชี้รีโปเก่า) → ผูก Vercel Git | decide | owner | `PRODUCT.md` §Live URL and deploy state (D9) |

## Open questions

- ข้อจำกัดที่ทราบ (PNG ตัดบรรทัดต่างจาก proof, สถานะ wrap ของชื่อไฟล์ยาว, caption สูงเกินครึ่งภาพ) ถูกบันทึกใน `PRODUCT.md` §Known limits และยังไม่มีแผนแก้ที่เขียนไว้
