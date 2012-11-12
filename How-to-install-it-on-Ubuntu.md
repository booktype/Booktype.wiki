# Ubuntu (10.04/12.04)

Instructions were tested on Ubuntu 10.04 and Ubuntu 12.04.

## Booktype with Sqlite3

### How to install

    sudo apt-get install python python-dev sqlite3 git-core python-pip python-virtualenv 
                         libjpeg-dev zlib1g-dev redis-server libxml2-dev libxslt-dev

    virtualenv --distribute mybooktype
    cd mybooktype
    source bin/activate
    pip install Django==1.3 South==0.7.5 unidecode lxml PIL

    git clone https://github.com/sourcefabric/Booktype.git

    ./Booktype/scripts/createbooki --database sqlite mybook

    source mybook/booki.env
    django-admin.py syncdb --noinput
    django-admin.py migrate
    django-admin.py createsuperuser

    django-admin.py runserver 0.0.0.0:8080

### How to run it again

    cd mybooktype
    source bin/activate
    source mybook/booki.env
    django-admin.py runserver 0.0.0.0:8080

## Booktype with PostgreSQL

### How to install

    sudo apt-get install python python-dev sqlite3 git-core python-pip python-virtualenv 
                         libjpeg-dev zlib1g-dev redis-server libxml2-dev libxslt-dev 
                         postgresql python-psycopg2

    virtualenv --distribute mybooktype
    cd mybooktype
    source bin/activate
    pip install Django==1.3 South==0.7.5 unidecode lxml PIL

    git clone https://github.com/sourcefabric/Booktype.git

    ./Booktype/scripts/createbooki --database postgresql mybook

    source mybook/booki.env
    django-admin.py syncdb --noinput
    django-admin.py migrate
    django-admin.py createsuperuser

    django-admin.py runserver 0.0.0.0:8080

### How to run it again

    cd mybooktype
    source bin/activate
    source mybook/booki.env
    django-admin.py runserver 0.0.0.0:8080

