# Django-Pytest-E-commerce

Mini-site e-commerce Django utilisé pour pratiquer les tests. L’application permet de parcourir un catalogue, de gérer un profil utilisateur et d’ajouter des produits aux favoris.

## Installation locale

Les dépendances de `master` sont celles d’un exercice historique, notamment Django 3.2.5. Utiliser un environnement virtuel dédié ; Python 3.9 est un point de départ pour les versions d’origine, pas une recommandation pour un nouveau projet.

```bash
git clone https://github.com/john7440/Django-Pytest-E-commerce.git
cd Django-Pytest-E-commerce
python -m venv .venv
```

Activer avec `./.venv/Scripts/Activate.ps1` sous PowerShell ou `source .venv/bin/activate` sous Linux/macOS. Puis, depuis la racine :

```bash
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Le site est disponible sur <http://127.0.0.1:8000/>. Une base SQLite est déjà versionnée ; conserver une copie si les données d’exemple doivent rester intactes.

## Tests par branche

| Branche | Scénarios | Commande |
| --- | --- | --- |
| `pytest-test` | Modèles, formulaires, routes et vues | `python -m pytest` |
| `fixture-test` | Scénarios pytest utilisant des fixtures | `python -m pytest` |
| `integration-test` | Accueil, favoris et utilisateurs | `python -m pytest` |
| `functional-test` | Parcours dans le navigateur avec Selenium | `python manage.py test` |

Choisir la branche avec `git switch <branche>` et installer les dépendances de cette branche dans un environnement séparé. Pour `functional-test`, prévoir Chrome et un ChromeDriver compatible, disponible dans le `PATH`.

## Origine

Adapté du [projet d’exercices OpenClassrooms](https://github.com/OpenClassrooms-Student-Center/4425126-testing-python-django). Ce dépôt contient les quatre branches listées ci-dessus ; `class-test` et `performance-test` ne sont pas disponibles ici.
