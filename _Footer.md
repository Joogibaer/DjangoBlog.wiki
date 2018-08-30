
# Terminal for Django

* python3 -m venv myvenv //create new virtual environment
* source myvenv/bin/activate //starts virtual envirnoment
* python manage.py runserver // run server
* python manage.py startapp blog. //create a new app called blog
* python manage.py makemigrations blog // magrat new model (make sure you add the new app in mystic/settings.pyInstalled_apps
* python manage.py migrate blog //installs createt migration

# Python anywhere

Bash console
* cd ~/http://baertschi.pythonanywhere.com/
* git pull

# Open Django Shell
* python manage.py shell
* from blog.models import Post
* Post.objects.all() 
* from django.contrib.auth.models import User
* User.objects.all() 
* me = User.objects.get(username=‘admin’)
* Post.objects.create(author=me, title='Sample title', text='Test')

# Source
## Fusionchart + Django DB
https://stackoverflow.com/questions/3984849/python-sample-programs-for-fusioncharts-to-integrate-with-mysql

## Django Webpage with bootstrap with db integration
https://www.youtube.com/watch?v=k4F5GMA5IoQ
## or
https://www.youtube.com/watch?v=B4Vmm3yZPgc
## Django Blog tutorial
https://tutorial.djangogirls.org/en/django_orm/