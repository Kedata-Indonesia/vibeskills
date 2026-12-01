---
name: kedata-test-database
description: "Use this skill to write integration tests that reuse the existing dev database instead of creating databases or collections. Trigger when writing test fixtures, a test harness, or CI jobs that touch MongoDB/Postgres."
version: 1.0.0
author: Kedata Indonesia
metadata:
  author: Kedata Indonesia <infra@kedata.online>
  tags:
    - engineering
    - testing
    - database
---

# Skill: Kedata Test Database — Pakai DB Dev, Jangan Bikin DB Baru

## Purpose

Setiap test integrasi yang membuat database atau koleksi baru akan menumpuk di cluster bersama sampai
batas kerasnya tercapai, dan saat itu **semua** project di cluster tersebut gagal menulis koleksi baru
— bukan hanya test yang bersalah. Skill ini menetapkan cara test menyentuh database: pakai database dev
yang sudah ada, tambahkan data, tandai datanya, lalu hapus hanya data itu.

Bukti nyata: 9 database `qurbanity_*_test` (41 koleksi masing-masing, total 369) memenuhi cluster
MongoDB Atlas M0 (batas 500 koleksi). Akibatnya project lain di cluster yang sama tidak bisa membuat
koleksi `settings`, dan perhitungan ongkir produksinya selalu gagal.

## When to Use

- User command: `/kedata-test-database`
- Menulis atau mengubah test integrasi yang menyentuh MongoDB/Postgres.
- Membuat test harness, fixture, helper `testsupport`, atau job CI yang menjalankan test integrasi.
- Menemukan test yang membuat database per file (`*_test`), menjalankan migrasi di database baru, atau
  membersihkan data dengan `DeleteMany({})` tanpa filter.

## Scope Boundaries

- `kedata-test-plan` memiliki dokumen `TEST_PLAN.md` dan traceability AC → kasus uji. Skill ini hanya
  mengatur **bagaimana** test menyentuh database.
- `kedata-backend-go` / `kedata-backend-node` / `kedata-backend-python` memiliki konvensi kode
  aplikasi dan migrasi. Skill ini tidak mengubah skema, hanya aturan pemakaian DB saat test.
- `kedata-deploy` memiliki environment produksi dan rahasia.

## Prerequisites

- URI database dev tersedia lewat env test, mis. `MONGODB_URI_TEST` (jangan hardcode di file test).
- Migrasi dev sudah dijalankan sekali oleh developer/CI, bukan oleh test.
- Untuk test yang butuh skema kosong: Docker tersedia untuk menjalankan Mongo/Postgres lokal.

## Steps

1. **Cek kapasitas cluster sebelum menambah apa pun.** Batas Atlas M0 adalah 500 koleksi per cluster.
   ```bash
   mongosh "$MONGODB_URI" --quiet --eval 'db.adminCommand({listDatabases:1}).databases.length'
   ```
   Kalau total koleksi mendekati batas, laporkan ke user sebelum menulis kode yang butuh koleksi baru.

2. **Satu database, yaitu database dev yang sudah ada.** Test membaca URI dari env dan nama database dari
   env (default nama DB aplikasi, mis. `qurbanity`). Tidak ada nama database per file test.

3. **Jangan jalankan migrasi di database dev.** Koleksi dev sudah ada. Migrasi hanya dijalankan developer
   atau CI saat menyiapkan environment, bukan di dalam badan test.

4. **Tandai data test, hapus hanya data itu.** Buat satu penanda unik per test (`testRun: "<uuid>"`,
   prefix id/nama `test-<uuid>`), lalu di cleanup:
   ```go
   db.Collection("participants").DeleteMany(ctx, bson.M{"testRun": runID})
   ```
   Dilarang `DeleteMany(ctx, bson.M{})`, `dropDatabase`, atau `createCollection` pada database bersama.

5. **Kalau benar-benar butuh skema kosong** (test migrasi, rollback, DDL), jalankan instance sementara di
   mesin lokal dan arahkan test ke sana lewat env terpisah:
   ```bash
   docker run -d --name mongo-test -p 27019:27017 mongo:7
   MONGODB_URI_TEST_LOCAL=mongodb://localhost:27019 go test -tags integration ./...
   ```
   Test wajib menolak URI yang mengandung `mongodb.net`/host produksi sehingga tidak mungkin menyentuh
   cluster bersama.

6. **CI memakai service container, bukan cluster dev.** Job test integrasi menyalakan Mongo/Postgres
   sendiri sebagai service (`services:` di GitHub Actions atau `docker compose`), lalu menjalankan test
   ke `localhost`. Cluster dev/prod tidak pernah menjadi target CI.

7. **Sediakan helper bersama, jangan copy-paste penyiapan** ke 16 file. Contoh untuk Go:
   ```go
   package testsupport

   func DB(t *testing.T) *mongo.Database          // MONGODB_URI_TEST + MONGODB_DB_TEST (default DB dev)
   func NewScope(t *testing.T) *Scope             // penanda unik + cleanup otomatis
   func (s *Scope) Track(coll string, id bson.ObjectID)
   func (s *Scope) Filter(coll string, filter bson.M)
   ```

8. **Verifikasi di akhir:** `go build ./...`, `go vet -tags integration ./...`, lalu test integrasi
   dijalankan ke DB dev (bukan cluster bersama) atau ke instance lokal. Pastikan jumlah koleksi cluster
   **tidak bertambah** setelah test: catat sebelum dan sesudah.

## Constraints & Guardrails

| Dilarang | Kenapa | Ganti dengan |
|---|---|---|
| `dbName := "app_<fitur>_test"` per file | satu kali jalan test = belasan database baru | satu nama DB dev dari env |
| `dropDatabase()` / `createCollection()` di cluster bersama | menghapus data dev dan memakan kuota koleksi | penanda + `DeleteMany` berfilter |
| `migrate.Up()` di dalam test | menciptakan 40+ koleksi tiap kali test jalan | migrasi dijalankan sekali di dev/CI |
| `DeleteMany({})` pada koleksi dev | menghapus data developer lain | filter penanda test |
| Test integrasi arah ke cluster dev dari CI | CI jalan berkali-kali sehari; kuota habis | service container lokal |

- Batas keras: MongoDB Atlas M0 **500 koleksi per cluster**. Melewatinya membuat semua penulisan yang
  butuh koleksi baru gagal dengan `cannot create a new collection -- already using 500 collections of 500`.
- Data test wajib bisa dibedakan dari data dev tanpa melihat timestamp; jangan mengandalkan urutan `_id`.
- Test yang butuh isolasi total tetap wajib lokal (Docker), bukan "sementara bikin DB baru di cluster".
- Kalau menemukan test lama yang melanggar, refactor dalam satu PR (helper bersama + semua file), bukan
  menambah pengecualian.

## Verification Checklist

- [ ] Tidak ada nama database per file test (`*_test`) di repo
- [ ] Tidak ada `dropDatabase`, `createCollection`, atau `migrate.Up()` di badan test terhadap DB bersama
- [ ] Semua cleanup memakai filter penanda test, bukan `DeleteMany({})` polos
- [ ] Test migrasi/rollback memakai instance lokal lewat env terpisah dan menolak host produksi
- [ ] Job CI integrasi memakai service container, bukan cluster dev/prod
- [ ] Jumlah koleksi cluster sama sebelum dan sesudah test dijalankan

## Example Output Structure

Saat melaporkan hasil refactor test database, tulis:

```
## Ringkasan
<n file> test dipindah ke database dev `<nama>`; tidak ada database/koleksi baru.

## Bukti
- koleksi cluster sebelum: 161, sesudah: 161
- `go build ./...` bersih, `go vet -tags integration ./...` bersih
- test yang dijalankan: <daftar>, hasil <lulus/skip>

## Sisa
- <test yang masih butuh skema kosong> → memakai MONGODB_URI_TEST_LOCAL (Docker)
```
