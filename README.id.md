<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Tenangin: aplikasi cek suasana hati

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Tenangin adalah layar cek kesehatan mental. Sapaan menanyakan perasaanmu, kamu memilih suasana hati dari Buruk sampai Sangat Baik, lalu daftar latihan ditampilkan.

**Bentuk produk:** aplikasi Flutter satu layar. Ini studi UI, bukan layanan kesehatan.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |
|---|
| <img src="https://i.postimg.cc/DzWt4FVn/Jepretan-Layar-2023-06-11-pukul-21-42-38.png" alt="Tenangin 1" width="200" /> |

Video demo: [Instagram](https://www.instagram.com/p/CtWpzL-BcmX/)

## Latar belakang

Cek harian seharusnya hanya butuh beberapa detik. Proyek ini melatih pemilih suasana hati dengan wajah emotikon dan daftar latihan singkat, tanpa paket tambahan.

## Fitur

**Cek harian**
- Header sapaan dengan pencarian.
- Pemilih suasana hati Bad, Fine, Well, dan Excellent.
- Daftar latihan.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.18.2 <3.0.0`) |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.3 (Dart SDK `>=2.18.2 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/tenangin.git
cd tenangin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
