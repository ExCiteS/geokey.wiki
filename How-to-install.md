1. Setup a [Postgres 9.1 database](https://help.ubuntu.com/community/PostgreSQL) 
2. Install [PostGIS extension from source](http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS21Ubuntu1310src)
3. Enable PostGIS and hstore extensions:
  - `CREATE EXTENSION postgis;`
  - `CREATE EXTENSION hstore;`
4. Install pip: `sudo apt-get install python-pip`
5. Install git: `sudo apt-get install git`
6. Checkout master branch: `git clone https://github.com/ExCiteS/opencommunitymaps.git`
7. `cd opencommunitymaps`
8. `pip install -r requirements.txt` (You may have to install the Python development headers beforehand: `sudo apt-get install python-dev`
  - There's a bug in django-oauth-provider causing the OAuth endpoints not to work properly; Hence, the package has to be updated to the latest commit to the master branch:
`pip install git+git://github.com/caffeinehit/django-oauth2-provider.git`
9. Change the database settings
  - Copy the file `core/settings/project.sample.py` to `core/settings/project.py`
  - Change the settings in `core/settings/project.py`
10. Setup the DB: `python manage.py syncdb --all`
11. Fake migrate the model: `python manage.py migrate --fake`
12. Run the server; e.g. `python manage.py runserver 0.0.0.0:8000`