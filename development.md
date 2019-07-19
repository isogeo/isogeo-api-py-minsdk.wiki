# Environnement de développement

Caractéristiques :

* utiliser de l'API en QA (tenir compte du certificat SSL)
* gérer les différents flots (_flow_) d'authentification oAuth2 :
  - _Client Credentials_ pour les applications dites de groupes
  - _Authorization Code_ pour les applications dites de l'utilisateur (qui passe par une interface pour entrer son login/mot de passe)
  - _Resource Owner Password Credentials_ pour les scripts sans interface

Voir [la documentation](http://help.isogeo.com/api/fr/authentication/concepts.html).

## Prérequis

Installer Python :

* une version de Python compatible (versions > 3.6+)
* de préférence en 64 bits

----

## Environnement

Créer un environnement virtuel :

```powershell
# environnement virtuel
python -m venv .venv_dev
.venv_dev/Scripts/activate
# MAJ pip et setuptools
python -m pip install -U pip setuptools
```

Installer les dépendances :

```powershell
# dépendances
# avec pip
python -m pip install -U -r .\requirements.txt
python -m pip install -U -r .\tests\requirements_test.txt
# ou avec pipenv
python -m pip install -U pipenv
python -m pipenv install --dev
```

----

## Installer le projet pour le développement

Depuis la racine du dossier :

```python
# installer le projet en mode éditable
# cf. https://pip.pypa.io/en/stable/reference/pip_install/#editable-installs)
python -m pip install -e .
```

----

## Configuration

* télécharger les fichiers d'authentification à l'API Isogeo (voir [la doc](http://help.isogeo.com/manager/fr/applications/details.html#application_authentication_json))
* compléter le fichier `.env` à partir du modèle situé à la racine du projet. Exemple :

```ini
# GLOBAL
ISOGEO_PLATFORM=qa
OAUTHLIB_INSECURE_TRANSPORT=1

# URLS
ISOGEO_API_URL=https://api.qa.isogeo.com/
ISOGEO_ID_URL=https://id.api.qa.isogeo.com/

# API - GROUP (Client Credentials)
ISOGEO_API_DEV_ID=
ISOGEO_API_DEV_SECRET=

# API - USER (Authorization Code)
ISOGEO_API_USER_CLIENT_ID=
ISOGEO_API_USER_CLIENT_SECRET=

# API - SCRIPTS (Legacy Workflow)
ISOGEO_API_SCRIPTS_CLIENT_ID=
ISOGEO_API_SCRIPTS_CLIENT_SECRET=

# USER
ISOGEO_USER_NAME=
ISOGEO_USER_PASSWORD=

# SHORTCUTS
ISOGEO_FIXTURES_METADATA_COMPLETE=
ISOGEO_WORKGROUP_TEST_UUID=
```

----

## Règles

### Formatage du code

Le projet s'appuie sur [black](https://github.com/python/black) pour formater automatiquement le code source. Un `git hook` peut également être utilisé afin de formater le code à chaque commit, via [pre-commit](https://pre-commit.com) en installant le _hook _configuré dans le fichier `.pre-commit-config.yaml` : 

```python
pre-commit install
```


