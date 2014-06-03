## Coding conventions

* We adhere to [PEP 8 code style recommendations](http://www.python.org/dev/peps/pep-0008/)

## Migrating the database

If you changed the model you need to update the database. As of version 1.6 Django does not support database migration, hence we use [South](http://south.aeracode.org/). We will switch to [Django's native migration](https://docs.djangoproject.com/en/dev/topics/migrations/) workflow as soon as the Django 1.7 has been released. 

Follow these steps to migrate the database:

1. Create the migration file for the app backend: `python manage.py schemamigration [appname] --auto`
2. Run the migration: `python manage.py migrate [appname]`

## Testing

We use [nose](https://github.com/nose-devs/nose/) and [coverage](http://nedbatchelder.com/code/coverage/) to run our tests.

To test the coverage run:

`coverage run manage.py test`

And create the coverage report:

`coverage html --include="/path/to/opencomap/*" --omit=*/migrations/*,*/tests/*`

The report can be found in the project root in the directory `htmlcov`