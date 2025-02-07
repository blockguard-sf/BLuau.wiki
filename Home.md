# BLuau

Welcome to the official **BLuau** wiki! 🚀

## Overview
BLuau is a Luau project inspired by CPython, featuring an integrated package management system.

## Objectives
- Provide a flexible environment for executing Luau code.
- Offer a robust package management system.
- Enable advanced customization via `sysconfig`.

## Useful Links
- [GitHub Repository](https://github.com/blockguard-sf/BLuau)
- [Documentation](https://github.com/blockguard-sf/BLuau/wiki)

---

# Installation

## Prerequisites
- LuaU installed
- Access to the GitHub repository

## Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/YOUR_REPO.git
   ```
2. Configure BLuau according to your needs.
3. Run your first script! 🎉

---

# Usage

## Import a package
```lua
local logger = require("logger")
logger.log("Hello, BLuau!")
```

## Package management
Packages are managed through an integrated system.

---

# Creating a Package

## Structure
A package must contain an `__init.py` file.

```plaintext
my_package/
  ├── __init.py
  ├── module1.luau
  └── module2.luau
```

## Example
```lua
local MyPackage = {}
function MyPackage.hello()
   print("Hello from MyPackage!")
end
return MyPackage
```

---

# sysconfig

## Présentation
Le module `sysconfig` permet la gestion de la configuration système.

## Exemples
```lua
local sysconfig = require("sysconfig")
sysconfig.set("path", "./packages")
print(sysconfig.get("path"))
```

---

# Permissions

## Gestion des permissions
Le package de permissions permet d'ajouter et de retirer des accès aux joueurs.

## Sauvegarde
Les changements sont stockés avec `rbxdss`.

---

# Contribuer

## Règles de style
- **Fonctions** : `camelCase()`
- **Variables locales** : `snake_case`
- **Constantes** : `MAJUSCULE_SNAKE_CASE`
- **Modules** : `PascalCase`

---

# FAQ

## Comment installer un package ?
Voir la section [Installation](Installation.md).

## Où signaler un bug ?
Ouvrir une issue sur GitHub.

---

Tu peux modifier et compléter selon tes besoins ! 😊

Welcome to the BLuau wiki!
