-- Tugas 4: Praktikum Pemrograman Basis Data (Looping)
-- Deskripsi: Implementasi LOOP dan WHILE dalam MySQL Stored Procedure

DELIMITER //

-- 1. Program MySQL menggunakan LOOP untuk menampilkan angka 1 sampai 10.
CREATE PROCEDURE ShowNumbers1to10()
BEGIN
    DECLARE counter INT DEFAULT 1;
    DECLARE result TEXT DEFAULT '';

    my_loop: LOOP
        SET result = CONCAT(result, counter, IF(counter < 10, ', ', ''));
        IF counter = 10 THEN
            LEAVE my_loop;
        END IF;
        SET counter = counter + 1;
    END LOOP my_loop;

    SELECT result AS 'Angka 1 sampai 10';
END //

-- 2. Program menggunakan WHILE LOOP untuk menghitung total angka dari 1 sampai 20.
CREATE PROCEDURE CalculateTotalSum()
BEGIN
    DECLARE i INT DEFAULT 1;
    DECLARE total INT DEFAULT 0;

    WHILE i <= 20 DO
        SET total = total + i;
        SET i = i + 1;
    END WHILE;

    SELECT total AS 'Total Penjumlahan 1 sampai 20';
END //

-- 3. Program FOR-style menggunakan WHILE untuk menampilkan bilangan genap dari 2 sampai 20.
CREATE PROCEDURE ShowEvenNumbers()
BEGIN
    DECLARE i INT DEFAULT 2;
    DECLARE result TEXT DEFAULT '';

    WHILE i <= 20 DO
        SET result = CONCAT(result, i, IF(i < 20, ', ', ''));
        SET i = i + 2;
    END WHILE;

    SELECT result AS 'Bilangan Genap 2 sampai 20';
END //

-- 4. Program untuk menghitung total belanja pelanggan.
CREATE PROCEDURE CalculateShoppingTotal()
BEGIN
    DECLARE total_belanja INT DEFAULT 0;
    DECLARE penambahan INT DEFAULT 50000;

    WHILE total_belanja < 500000 DO
        SET total_belanja = total_belanja + penambahan;
    END WHILE;

    SELECT CONCAT('Rp', FORMAT(total_belanja, 0, 'id_ID')) AS 'Total Belanja Akhir';
END //

DELIMITER ;

-- Cara Menjalankan untuk Tes:
-- CALL ShowNumbers1to10();
-- CALL CalculateTotalSum();
-- CALL ShowEvenNumbers();
-- CALL CalculateShoppingTotal();



## Bukti Eksekusi Program
Berikut adalah hasil running dari Stored Procedure:

### 1. Menampilkan Angka 1-10
![Hasil No 1](hasil1.png)

### 2. Total Angka 1-20
![Hasil No 2](hasil2.png)

### 3. Bilangan Genap 2-20
![Hasil No 3](hasil3.png)

### 4. Total Belanja Pelanggan
![Hasil No 4](hasil4.png)
