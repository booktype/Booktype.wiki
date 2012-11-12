# Debian

Instructions were tested on Debian 6. We assume your Python Virtual Environment is called 'mybooktype' and your Booktype project is called 'mybook'. Feel free to change it.

Be careful you have correct access permissions.

## Booktype with Sqlite3

This example works with Sqlite3 and Python built in web server. This method is not recommended for the production server.

### How to install

    # Install needed packages as root
    apt-get install python python-dev sqlite3 git-core python-pip python-virtualenv 
                         redis-server libxml2-dev libxslt-dev

    # Create Python Virtual Environment and install needed Python modules
    virtualenv --distribute mybooktype
    cd mybooktype
    source bin/activate
    pip install Django==1.3 South==0.7.5 unidecode lxml PIL

    # Fetch Booktype source
    git clone https://github.com/sourcefabric/Booktype.git

    # Create Booktype project
    ./Booktype/scripts/createbooki --database sqlite mybook

    # Initialise Booktype
    source mybook/booki.env
    django-admin.py syncdb --noinput
    django-admin.py migrate
    django-admin.py loaddata documentation_licenses
    django-admin.py createsuperuser

    # Start server
    django-admin.py runserver 0.0.0.0:8080

### How to run it again

    cd mybooktype
    source bin/activate
    source mybook/booki.env
    django-admin.py runserver 0.0.0.0:8080

## Booktype with PostgreSQL

This example works with PostgreSQL and Python built in web server. Version of PostgreSQL server depends of your distribution. This method is recommended for the production server.

### How to install

    # Install needed packages as root 
    apt-get install python python-dev sqlite3 git-core python-pip python-virtualenv 
                         redis-server libxml2-dev libxslt-dev postgresql python-psycopg2

    # Create Python Virtual Environment and install needed python modules
    virtualenv --distribute mybooktype
    cd mybooktype
    source bin/activate
    pip install Django==1.3 South==0.7.5 unidecode lxml PIL

    # Fetch Booktype source
    git clone https://github.com/sourcefabric/Booktype.git

    # Create Booktype project
    ./Booktype/scripts/createbooki --database postgresql mybook

    # Become PostgreSQL user
    su - postgres

    # Create PostgreSQL user and enter password
    createuser -SDRP booktype

    # Create PostgreSQL database
    createdb -E utf8 -O booktype booktype

    # Exit from being PostgreSQL user
    exit

Allow connections to database booktype for user booktype. This can depend of your requirements. Edit /etc/postgresql/8.4/main/pg_hba.conf  (full file name depends of PostgreSQL version) file and put this inside.

    local   booktype    booktype                      md5

Restart PostgreSQL server after this.

    service postgresql restart

You will need to enter database info in the settings file. Edit mybooktype/mybook/settings.py file and put this as database info (you will need to enter username password also).

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'booktype',                      
            'USER': 'booktype',
            'PASSWORD': 'ENTER PASSWORD HERE',
            'HOST': 'localhost',
            'PORT': ''
        }
    }


You can continue now with initialisation.

    source mybook/booki.env
    django-admin.py syncdb --noinput
    django-admin.py migrate
    django-admin.py loaddata documentation_licenses
    django-admin.py createsuperuser

    # Run server
    django-admin.py runserver 0.0.0.0:8080

### How to run it again

    cd mybooktype
    source bin/activate
    source mybook/booki.env
    django-admin.py runserver 0.0.0.0:8080