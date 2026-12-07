> [!WARNING]
> **This branch is frozen.** It keeps the original Python version of Forza Painter 6, and it is no longer maintained. A rewrite in Rust is in progress: see the [repository home page](https://github.com/seitanmeitoo/ForzaPainter6).

[🇬🇧 English](../../README.md) | **🇫🇷 Français**

# Forza Painter 6

[![License: MIT](https://img.shields.io/github/license/seitanmeitoo/ForzaPainter6)](../../LICENSE)

Outil qui convertit une image en formes géométriques (rectangles + ellipses tournées) et les exporte en JSON pour l'éditeur de vinyles de **Forza Horizon 6**.

> Cette branche garde l'implémentation Python d'origine, dans [legacy/](../../legacy/).

## État

| Étape | Statut |
|---|---|
| Génération Python + GUI Tkinter (étape 1) | ✅ archivée dans [legacy/](../../legacy/) |

## Fonctionnalités

### Génération
- Charge n'importe quelle image (PNG / JPG / BMP)
- Détection automatique du canal alpha. Si l'image est transparente, choix entre :
  - **Garder la transparence** (mode sticker) : aucune forme posée sur les zones vides
  - **Remplacer par une couleur opaque** (color picker)
- **6 presets** de qualité ajustables par sliders ; nombre de formes plafonné à **3000** (limite FH6)
- **6 types de formes** : rectangles et ellipses tournées (natifs FH6, sans perte) ; cercles, ellipses, carrés tournés, triangles (convertis/approximés à l'export)
- Génération en arrière-plan avec preview live et progression

### Amener les formes dans FH6
- **Export JSON** compatible FH6 / forza-painter

## Version Python (legacy)

L'ancienne application (GUI Tkinter + moteur de génération en Python, accélération GPU CuPy optionnelle) reste fonctionnelle dans [legacy/](../../legacy/) :

```
pip install -r legacy/requirements.txt
python legacy/main.py
```

## Crédits

Voir [NOTICES.md](../../NOTICES.md) pour la chaîne complète d'attribution.
