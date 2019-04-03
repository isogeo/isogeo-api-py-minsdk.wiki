# Développement

## Environnement de développement

Caractéristiques :

* utilisation de l'API en QA (certificat SSL requis + exception navigateur)

### Prérequis

Installer Python :

* une version de Python compatible (versions > 3.6+)

Installer les dépendances dans un environnement virtuel :

```powershell
# avec une installation Python propre
python -m venv .devenv
.devenv/Scripts/activate
pip install -U -r .\requirements.txt
# si pipenv
pipenv install --dev
```
