<p align="center">
  <img src="https://raw.githubusercontent.com/giannihz/SoulPets-docs/main/banner.png" width="900">
</p>

<h1 align="center">🐾 SoulPets</h1>

<p align="center">
  <b>Custom 3D companion pets with particle effects and an in-game GUI</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-1.21+-brightgreen?style=for-the-badge">
  <img src="https://img.shields.io/badge/Platform-Paper%20%7C%20Spigot-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Feature-Cosmetic-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge">
</p>

---

## 🚀 Overview

**SoulPets** adds custom 3D floating pets that follow players around, with animated particle trails and smooth walking animation.

* 🎨 Any skin via base64 or a `textures.minecraft.net` URL
* ✨ 6 switchable particle effects
* 🖱️ In-game GUI, no commands to memorize
* 💾 SQLite or MySQL storage

Built for servers that want a **cosmetic feature players will actually use**.

---

## ✨ Key Features

### 🎨 Custom Textures

* Use any Minecraft skin via base64 or URL
* Predefined pets (Cat, Dragon, etc.) tied to permissions

### ✨ Particle Effects

* Heart, End Rod, Flame, Snowflake, Witch, Enchant
* Switchable per player, per pet

### 🖱️ In-Game GUI

* Manage your pet and particle from `/mascota menu`

### 💾 Flexible Storage

* SQLite for simple setups, MySQL for networks

---

## 🎮 Commands

```
/mascota
/mascota menu
/mascota <base64|url>
/mascota particula <type>
/mascota quitar
/mascota give <player> <type>
/mascota reload
```

---

## ⚙️ Permissions

| Permission                       | Description                                  | Default |
| --------------------------------- | --------------------------------------------- | ------- |
| `mascotas.custom`                | Allows using custom pets via URL/base64       | false   |
| `mascotas.admin`                 | Allows giving pets and reloading              | op      |
| `mascotas.tipo.<id>`             | Access to a specific predefined pet           | false   |
| `mascotas.particula.<name>`      | Access to a specific particle effect          | true    |

---

## 📦 Installation

1. Drop `SoulPets.jar` into your `plugins` folder
2. Restart the server
3. Configure predefined pets and storage type in `config.yml`

---

## 🔧 Requirements

* Java 21+
* Paper / Spigot 1.21+

---

## 🧪 Compatibility

* ✔ Paper
* ✔ Spigot
* ✔ Purpur

---

## 📥 Download

👉 [SoulPets.jar](https://giannihz.info/soulpets)

---

## 👨‍💻 Developer

**GianniHz**

---

## ⭐ Support

If you like this project:

* ⭐ Star the repository
* 🚀 Use it on your server
* 💡 Suggest improvements

---

## 📜 License

Private plugin — documentation public only.

---
