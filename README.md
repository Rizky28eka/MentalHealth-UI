<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Tenangin: mood check-in app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Tenangin is a mental health check-in screen. A greeting asks how you feel, you pick a mood from Bad to Excellent, and a list of exercises follows.

**Product form:** a single-screen Flutter app. It is a UI study, not a health service.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |
|---|
| <img src="https://i.postimg.cc/DzWt4FVn/Jepretan-Layar-2023-06-11-pukul-21-42-38.png" alt="Tenangin 1" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/CtWpzL-BcmX/)

## Background

A daily check-in should take seconds. This project practises a mood picker with emoticon faces and a short exercise list, without extra packages.

## Features

**Check-in**
- Greeting header with search.
- Mood picker with Bad, Fine, Well and Excellent.
- List of exercises.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.18.2 <3.0.0`) |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.3 (Dart SDK `>=2.18.2 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/tenangin.git
cd tenangin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
