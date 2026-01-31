# Bookstore + DRF

Projeto Django inicializado com Poetry, incluindo Django Rest Framework (DRF).

## Requisitos
- Python 3.12
- Poetry
- Git (para versionamento)
- GitHub CLI (opcional, para PR)

## Instalação
```
poetry init -n
poetry add django djangorestframework
poetry update
poetry run django-admin startproject bookstore .
```

## Configuração
Adicionar `rest_framework` em `bookstore/settings.py` dentro de `INSTALLED_APPS`.

## Executar
```
poetry run python manage.py runserver
```

## Status do Projeto
- Django e DRF instalados via Poetry
- `rest_framework` habilitado em `INSTALLED_APPS`
- Servidor validado com `runserver`


## Git e GitHub
```
git config user.name "Lcbzinho"
git config user.email "bassanilucas055@gmail.com"

git init
git add -A
git commit -m "Add Django bookstore with DRF via Poetry"

git branch -M main
git remote add origin https://github.com/Lcbzinho/taskzinhu.git
git push -u origin main

git checkout -b feature/add-drf
git push -u origin feature/add-drf
```
Crie o Pull Request no GitHub (ou usando `gh pr create`).
