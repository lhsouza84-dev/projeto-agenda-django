Iniciar o projeto Django

```
python -m venv venv
. venv/bin/activate
pip install django
django-admin startproject project .
python manage.py startapp contact

```
Configurar o git

```
git config --global user.name 'seu-nome'
git config --global user.email 'seu-email@seu-email'
git config --global init.defaultBranch main
git init
git remote add origin URL_DO_GIT
git add .
git commit -m 'Mensagem'
git push origin main -u # This command is only needed once
git push # Whenever you want to send the files 

```
migrando a base de dados do django
```
python manage.py makemigrations
python manage.py migrate

```
Criando e modificando a senha de um super usuário Django
```
python manage.py createsuperuser
python manage.py changepassword USERNAME
```