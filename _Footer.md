# Git
create local git repo
> Git init

> Git config —global user.name “Your Name”

> Git config —global user.email you@example.com

Create “.gitignore” file in repo dir // the “.” Is important
Insert (nano) //those files wont be pushed to the repo

* ``*.pyc``<br/>
* ``*~``<br/>
* ``__pycache__``<br/>
* ``myvenv``<br/>
* ``db.sqlite3``<br/>
* ``/static``<br/>
* ``.DS_Store``<br/>

> Git status

> Git add —all

> Git commit -m “My first commit”

> Git remote add origin https://github.com/Joogibaer/DjangoBlog.git

> Git push -u origin master

***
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

***
# Python anywhere

Bash console
> cd ~/http://baertschi.pythonanywhere.com/

Download new version from GIT
> git pull

start virtual envirnoment
> workon baertschi.pythonanywhere.com

Static file Error
> python manage.py collectstatic

Add ind setting.py
> STATIC_URL = '/static/' . 
> PROJECT_DIR = os.path.dirname(os.path.abspath(__file__)) . 
> STATIC_ROOT = os.path.join('static') . 

Restarting Django
> touch /var/www/your_domain_wsgi.py

***
# Open Django Shell
## QuerySet
> python manage.py shell

> from blog.models import Post

> Post.objects.all() 

> from django.contrib.auth.models import User

> User.objects.all() 

> me = User.objects.get(username=‘admin’)

> Post.objects.create(author=me, title='Sample title', text='Test')

Filter by author
> Post.objects.filter(author=me)

Filter by title
> Post.objects.filter(title__contains='title')

Filter by Publish date
> from django.utils import timezone

> Post.objects.filter(published_date__lte=timezone.now())

Get instance of Post
> post = Post.objects.get(title="Sample title")

Publish active instance
> post.publish()

Ordering by create date
> Post.objects.order_by('created_date')

Ordering by add date
> Post.objects.order_by('-created_date')

Chaining QuerySet
> Post.objects.filter(published_date__lte=timezone.now()).order_by('published_date')

exit
> exit()

***
# Source
Fusionchart + Django DB<br/>
https://stackoverflow.com/questions/3984849/python-sample-programs-for-fusioncharts-to-integrate-with-mysql<br/>
Django Webpage with bootstrap with db integration<br/>
https://www.youtube.com/watch?v=k4F5GMA5IoQ<br/>
https://www.youtube.com/watch?v=B4Vmm3yZPgc<br/>
Django Blog tutorial<br/>
https://tutorial.djangogirls.org/en/django_orm/