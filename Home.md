### PostgreSQL Database Download

* https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
* Default Postgres port 5432

### Define Postgres password
* \password postgres
* \l see Database info

### from pdAdmin create new Server
* from propertis set security setting

### install some postgres pakage
* pip install psycopg2
* 

### change and set postgres in setting
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'datbasename',
        'USER': 'a_user',
        'PASSWORD': 'a_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

### use Migrate to create stufe in database
* py manage.py migrate

### Model filds info 
* https://docs.djangoproject.com/en/3.0/ref/models/fields/

