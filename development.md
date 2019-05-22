# Développement

## Environnement de développement

Caractéristiques :

* utilisation de l'API en QA (tenir compte du certificat SSL)

### Prérequis

Installer Python :

* une version de Python compatible (versions > 3.6+)
* de préférence en 64 bits

### Environnement virtuel

Installer les dépendances dans un environnement virtuel :

```powershell
# environnement virtuel
python -m venv .venv_dev
.venv_dev/Scripts/activate
```

### Installer le projet pour le développement

Depuis la racine du dossier :

```python
# installer le projet en mode éditable
# cf. https://pip.pypa.io/en/stable/reference/pip_install/#editable-installs)
pip install -e .
```
