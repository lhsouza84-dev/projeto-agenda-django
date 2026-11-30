Iniciar o projeto Django

```
python -m venv venv
. venv/bin/activate
pip install django
django-admin startproject project .

```
Configurar o git

```
git config --global user.name 'seu-nome'
git config --global user.email 'seu-email@seu-email'
git config --global init.defaultBranch main
git init
git add .
git commit -m 'Mensagem'
git remote add origin URL_DO_GIT