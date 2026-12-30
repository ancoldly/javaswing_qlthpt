# High School Exam Manager

A Java Swing desktop app for managing candidates in Vietnam's national high school graduation exam. It handles candidate records, exam schedules, scores and university applications. The interface is in Vietnamese.

## Features

**Administrators**

- Add, edit, search and delete candidate records
- Manage exam schedules and exam scores
- Record school grades and calculate the 5-term, 6-term and grade 12 averages
- Manage university application choices
- Calculate graduation scores for THPT and GDTX candidates

**Candidates**

- Register and log in with their citizen ID (CCCD) number
- Look up their own information
- Change their password

## Tech stack

Java 18, Swing, JDBC, Microsoft SQL Server

## Getting started

You need JDK 18, SQL Server and the [Microsoft JDBC Driver](https://learn.microsoft.com/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server) (the project uses 11.2.1).

1. Clone the repository, open it in IntelliJ IDEA and add the JDBC driver JAR as a library.

2. Create a database named `QUANLITHI`. The repository has no SQL script, but the code uses these tables:

   | Table | Columns |
   | --- | --- |
   | `DangNhap` (logins) | `Tendangnhap`, `Matkhau` |
   | `ThongTin` (candidates) | `Cccd`, `Hovaten`, `Sinhnhat`, `Gioitinh`, `Dienuutien`, `Khuvuc`, `Diachi`, `Thpt` |
   | `LichThi` (schedule) | `Cccd`, `Monthi`, `Ngaythi`, `Giothi` |
   | `DiemThi` (exam scores) | `Cccd`, `Diemtoan`, `Diemvan`, `Diemanh`, `Diemly`, `Diemhoa`, `Diemsinh`, `Diemsu`, `Diemdia`, `Diemgdcd` |
   | `HocBa` (school grades) | `Cccd`, `Hovaten`, `Monhoc`, `Tbhk1lop10`, `Tbhk2lop10`, `Tbhk1lop11`, `Tbhk2lop11`, `Tbhk1lop12`, `Tbhk2lop12`, `Tbcanam12`, `Tb6ky`, `Tb5ky` |
   | `NguyenVong` (applications) | `Cccd`, `Thutunguyenvong`, `Truongdaihoc`, `Matruong`, `Nganh`, `Manganh`, `Phuongthuc`, `Tohopmon` |

   Use `NVARCHAR` for text columns so Vietnamese is stored correctly.

3. Add a `DangNhap` row with the username `admin` to create the administrator.

4. Copy `.env.example` to `.env` in the project root and set your SQL Server login. The app connects to `localhost:1433`.

5. Run `Controller.Enterlogin`.

## Project structure

```text
src/
├── Connection/   # SQL Server connection and query helpers
├── Controller/   # Login flow and main event handling
├── Model/        # Candidates, scores, schedules and applications
└── View/         # Swing windows
```

## Limitations

This is a learning project. Passwords are stored in plain text and SQL statements are built by joining strings, so do not use it with real candidate data. The scoring formula dates from 2023 and may not match current rules.
