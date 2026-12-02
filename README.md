## 1. SQL
-  in tabel users(id, name, role), absensi (id, user_id, tanggal, status)
## get all users with role operator
![Bukti SQL  ](images/sql1.png)

## hitung total kehadiran (status H) untuk setiap user
![Bukti SQL  ](images/sql2.png)

## show user yang tidak pernah memiliki absensi hadir
![Bukti SQL  ](images/sql3.png)
(0 rows karena di seeder, setiap user mendapat ~23 hari absensi acak (H/I/TK), sehingga semua user kebetulan minimal punya 1 status 'H'.)


### 2. SQL
-  rekap absensi per user (use func agregasi + kondisi logika dalam satu query)
## query sql native dengan kolom jumlah hadir(H), izin (I), dan tanpa ketergan (TK)

![Bukti SQL  ](images/sql4.png)
