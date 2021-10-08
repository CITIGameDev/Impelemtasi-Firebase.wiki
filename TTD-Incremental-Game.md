# Technical Design Document
# CONTENT VERSION HISTORY
![](https://i.ibb.co/4t0Kp0h/Version.png)
# 1. Introduction
Incremental Game adalah Sebuah Game yang Gameplaynya yaitu Player/User yang melakukan aksi seperti Tap layar berulang kali. Game ini akan mempunyai sebuah sistem Upgrade & Unlock Resources untuk meningkatkan Status di dalam game.
## 1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama penggemar game Clicker agar dapat dimainkan di waktu luang aktifitas para pemain. Tujuan dari game ini adalah untuk mengumpulkan Coin sebanyak mungkin. Player dapat dapat membuka dan meningkatkan Resources.
## 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut :

•  Tap

•  Auto Collect

•  Coins

•  Upgrade Status

•  Resources Unlocking

•  Achievment

# 2. Technical Overview
## 2.1 Target System Requirements
Platform/OS: Android 4.4 API 16
RAM: 1 GB
## 2.2 Tool Used
![](https://i.ibb.co/0msjGrj/Tool.png)
## 2.3 Engine & Middleware
Game ini dibuat dengan menggunakan Unity2D game engine Unity 2018 3.3f1.
## 2.4 File Format
![](https://i.ibb.co/Q6Q6rJc/Type.png)
# 2.5 Technical Code
## 2.5.1 Technical Specification
![](https://i.ibb.co/YZ9XxzF/Plat.png)
# 3. Technical Feature
## 3.1 Tap Collecting
Saat berada pada game, Coin akan terus bertambah jika User/Player Tap pada Playfield game namun jika Player ingin mengumpulkan banyak coin akan membutuhkan waktu yang cukup lama.
### 3.1.1 Solution 1  - Auto Collecting
Pada game ada sebuah script yang membuat system Auto Collecting dengan ketentuan waktu jumlah dari coin yang di dapat, Jadi dengan begitu Player dapat mendapatkan tambahan Coin walaupun tidak tap pada Playfield.
### 3.1.2 Solution 2  - Upgrade & Unlock Resources
Pada game ada sebuah script yang membuat system Upgrade & Unlock Resources, Dengan fitur ini Player dapat meningkatkan jumlah dari Coin yang di dapat pada system Auto Collecting dan juga mendapatkan Coin yang banyak dalam sekali tap dengan jumlah banyak.
### 3.1.3 Selected Solution
Solusi Upgrade & Unlock Resources dipilih karena Player dapat meningkatkan jumlah Coin yang di dapat dengan fitur tersebut. Dan juga pada fitur ini dapat meningkatkan jumlah Coin yang di dapat pada fitur Auto Collecting.
# 4. Technical Design
## 4.1 Class Diagram
![](https://i.ibb.co/dPWgYKv/Class-Diag.png)
## 4.2 Activity Diagram
![](https://i.ibb.co/Tr4MVt6/Activity.png)
# 5. Administrative Data
Firebase : lolimilkitaa@gmail.com


