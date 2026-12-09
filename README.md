# Tələbələrin kurslara qeydiyyatı — Fərdi SQL layihəsi

Verilənlər bazası fənni üzrə fərdi SQL layihəsi (Payız 2026).
Qeydiyyat ofisinin bir böyük "spreadsheet" cədvəli normallaşdırılaraq
relyasiyalı verilənlər bazası ilə əvəz olunur.

## Tələbə məlumatları

- **Ad, Soyad:** Mirtalib Əmirli
- **Tələbə ID:** <TELEBE_ID>
- **İstifadə olunan DBMS:** MySQL 8

## Repozitoriyanın strukturu

| Fayl | Təyinatı |
| --- | --- |
| `README.md` | Layihə haqqında ümumi məlumat və işlətmə təlimatı |
| `normalization.pdf` | Hissə 1 — anomaliyalar və 1NF → 2NF → 3NF addımları |
| `er_diagram.png` | Hissə 2 — son 3NF dizaynının ER diaqramı |
| `schema.sql` | Hissə 3 — `CREATE TABLE` əmrləri, açarlar və məhdudiyyətlər |
| `data.sql` | Hissə 4 — nümunə məlumatların `INSERT` əmrləri |
| `queries.sql` | Hissə 5 — Q1–Q12 sorğuları |

## Necə işlətmək

Fayllar mütləq aşağıdakı ardıcıllıqla işlədilməlidir:

`schema.sql` → `data.sql` → `queries.sql`

### MySQL 8 (komand sətri)

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS course_registration;"
mysql -u root -p course_registration < schema.sql
mysql -u root -p course_registration < data.sql
mysql -u root -p course_registration < queries.sql
```

`schema.sql` faylı `DROP TABLE IF EXISTS ...` əmrləri ilə başlayır,
ona görə də onu bir neçə dəfə təkrar işlətmək mümkündür.

## Verilənlər bazasının dizaynı (qısa icmal)

Son dizayn 3NF-dədir və 6 cədvəldən ibarətdir:

- `departments` — fakültələr (ad, bina)
- `instructors` — müəllimlər, hər biri bir fakültəyə aiddir
- `students` — tələbələr (e-poçt unikaldır)
- `student_phones` — tələbənin telefon nömrələri (1NF üçün ayrıca cədvəl)
- `courses` — kurslar (kredit, fakültə, müəllim)
- `enrollments` — tələbə ↔ kurs ↔ semestr qeydiyyatları və qiymətlər

## Vəziyyət

- [x] Layihə strukturu və README
- [ ] Normallaşdırma (`normalization.pdf`)
- [ ] ER diaqramı (`er_diagram.png`)
- [ ] Sxem (`schema.sql`)
- [ ] Nümunə məlumatlar (`data.sql`)
- [ ] Sorğular (`queries.sql`)
