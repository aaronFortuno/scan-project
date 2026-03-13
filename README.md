# scan-project

Script en Python que escaneja tots els arxius de text i codi d'un projecte, comptant les línies de cadascun i generant un informe resum.

## Funcionalitats

- Escaneja recursivament directoris i subdirectoris
- Discrimina entre **arxius font** (`.py`, `.js`, `.html`, `.css`, `.json`, `.tsx`, etc.) i **arxius de text** (`.txt`, `.md`, `.rst`, etc.)
- Respecta els patrons definits a `.gitignore`
- Ignora fitxers i carpetes ocultes (que comencen per `.`)
- Genera un informe amb el desglossament per categoria

## Ús

```bash
# Escanejar el directori actual
python scan_project.py

# Escanejar un directori específic
python scan_project.py /ruta/al/projecte
```

L'informe es genera automàticament a l'arrel del directori escanejat amb el nom `resum_<nom_carpeta>.txt`.

## Exemple de sortida

```
RESUM DEL PROJECTE [el-meu-projecte]
==================================================
ARXIUS FONT (codi)
------------------------------
  src/main.py - 120 línies
  src/utils.py - 45 línies
  Subtotal: 165 línies en 2 fitxers

ARXIUS DE TEXT (documentació)
------------------------------
  README.md - 30 línies
  Subtotal: 30 línies en 1 fitxers

==================================================
TOTAL: 195 línies en 3 fitxers
  Font: 165 línies | Text: 30 línies
```

## Llicència

Aquest projecte està llicenciat sota la [GNU General Public License v3.0](LICENSE).
