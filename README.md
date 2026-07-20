DROP TABLE IF EXISTS absensi;
DROP TABLE IF EXISTS cuti;
DROP TABLE IF EXISTS users;
DROP TABLE IF EXISTS admin;

CREATE TABLE admin (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50),
    password VARCHAR(50),
    nama VARCHAR(100)
);

INSERT INTO admin(username,password,nama)
VALUES
('admin','admin123','Administrator');

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100),
    password VARCHAR(20)
);

INSERT INTO users(nama,password) VALUES
('Wawan Setiawan Syam','97367'),
('Andri Sri Julianta HS','0847'),
('Nur Inta Febrianti','5467'),
('Nur Alaidah Marhabang','0987'),
('Ardesi','5387'),
('Suhardevi','2568'),
('Gilang Ferahza A','6681'),
('dr. Diana Marshanda Nur','9390');

CREATE TABLE absensi (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    tanggal DATE,
    jam_masuk TIME,
    jam_pulang TIME,
    status VARCHAR(20),
    keterangan TEXT
);

CREATE TABLE cuti (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    tanggal_mulai DATE,
    tanggal_selesai DATE,
    alasan TEXT,
    status VARCHAR(20)
);

INSERT INTO absensi(user_id,tanggal,jam_masuk,jam_pulang,status,keterangan)
VALUES
(1,CURDATE(),'07:30:00','16:00:00','Hadir',''),
(2,CURDATE(),'07:35:00','16:05:00','Hadir','');

INSERT INTO cuti(user_id,tanggal_mulai,tanggal_selesai,alasan,status)
VALUES
(4,CURDATE(),CURDATE(),'Keperluan keluarga','Menunggu');

SELECT * FROM admin;
SELECT * FROM users;
SELECT * FROM absensi;
SELECT * FROM cuti;
