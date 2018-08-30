# Git
create local git repo
> Git init    

> Git config —global user.name “Your Name”

> Git config —global user.email you@example.com

Create “.gitignore” file in repo dir // the “.” Is important
Insert (nano) //those files wont be pushed to the repo

*  *.pyc
* *~
* __pycache__
* myvenv
* db.sqlite3
* /static
* .DS_Store

> Git status

> Git add —all

> Git commit -m “My first commit”

> Git remote add origin https://github.com/Joogibaer/DjangoBlog.git

> Git push -u origin master


# Terminal for Django
create new virtual environment
> python3 -m venv myvenv 

starts virtual envirnoment
> source myvenv/bin/activate 

run server
> python manage.py runserver 

create a new app called blog
> python manage.py startapp blog. 

migrat new model (make sure you add the new app in mystic/settings.pyInstalled_apps
> python manage.py makemigrations blog 

installs createt migration
> python manage.py migrate blog 

# Python anywhere

Bash console
> cd ~/http://baertschi.pythonanywhere.com/

> git pull

# Open Django Shell
> python manage.py shell

> from blog.models import Post

> Post.objects.all() 

> from django.contrib.auth.models import User

> User.objects.all() 

> me = User.objects.get(username=‘admin’)

> Post.objects.create(author=me, title='Sample title', text='Test')

# Source
## Fusionchart + Django DB
https://stackoverflow.com/questions/3984849/python-sample-programs-for-fusioncharts-to-integrate-with-mysql

## Django Webpage with bootstrap with db integration
https://www.youtube.com/watch?v=k4F5GMA5IoQ
## or
https://www.youtube.com/watch?v=B4Vmm3yZPgc
## Django Blog tutorial
https://tutorial.djangogirls.org/en/django_orm/