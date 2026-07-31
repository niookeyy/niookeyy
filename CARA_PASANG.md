# Cara Pasang Modul Supplier ke Project Matchaboy POS

## 1. Backend (backendmatcha)
Salin/timpa file-file berikut ke project backend asli kamu:
- `prisma/schema.prisma`            -> timpa (sudah termasuk model Supplier & SupplierPurchase)
- `prisma/migrations/20260731080000_add_supplier/migration.sql` -> tambahkan folder ini
- `src/supplier/*.ts`               -> folder baru, salin semua
- `src/app.module.ts`               -> timpa (sudah daftar SupplierModule)

Lalu jalankan di terminal:
```bash
npx prisma generate
npx prisma migrate deploy   # atau: npx prisma migrate dev
npm run start:dev
```

Endpoint baru yang tersedia:
- POST   /suppliers                 - tambah supplier
- GET    /suppliers?search=...      - list supplier + ringkasan total belanja
- GET    /suppliers/:id             - detail supplier + riwayat pembelian
- PATCH  /suppliers/:id             - update supplier
- DELETE /suppliers/:id             - hapus (atau nonaktifkan jika sudah ada histori pembelian)
- GET    /suppliers/:id/purchases   - riwayat pembelian dari supplier itu
- POST   /suppliers/:id/purchases   - catat pembelian baru (opsional auto-restock bahan baku)
- DELETE /suppliers/purchases/:purchaseId - hapus 1 catatan pembelian

## 2. Frontend (frontend)
Salin/timpa file-file berikut:
- `app/suppliers/page.tsx`          -> folder baru, halaman Supplier
- `app/components/Sidebar.tsx`      -> timpa (sudah ada menu "Supplier")

Lalu jalankan: `npm run dev`, buka menu **Supplier** di sidebar (role OWNER & ADMIN).

## Catatan
- Saat mencatat pembelian, kamu bisa mengaitkannya ke bahan baku tertentu di dropdown
  — kalau dikaitkan, stok bahan baku itu otomatis bertambah dan modal per satuan
  (costPerUnit) dihitung ulang, memakai logika yang sama dengan modul Bahan Baku.
- Kalau tidak dikaitkan ke bahan baku, pembelian tetap tercatat sebagai riwayat/histori saja.
- Supplier yang sudah punya riwayat pembelian tidak akan dihapus permanen saat ditekan
  "Hapus" — otomatis dinonaktifkan saja, supaya data histori tidak rusak.
