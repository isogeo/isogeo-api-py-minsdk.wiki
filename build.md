# Build and deploy

## Build

> TO DOC

## Deploy

Déploiement manuel sur [PyPi](https://pypi.org/project/isogeo-pysdk/3.8.3/) :

* installer `twine`
```cmd
pip install -U twine
```
* *upload* le contenu de `dist` dans PyPi en utilisant le `<token_api>` qui se trouve dans l'entrée "PyPi - Isogeo" du KeePass Dev

```
python -m twine upload ./dist/* -r pypi -u __token__ -p <token_api> --verbose --skip-existing
```


> TO DOC
