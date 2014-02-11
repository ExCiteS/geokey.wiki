## Coding conventions

* We use 4-spaced tabs for indentation

## Migrating the database

If you changed the model you need to update the database. As of version 1.6 Django does not support database migration, hence we use [South](http://south.aeracode.org/). We will switch to [Django's native migration](https://docs.djangoproject.com/en/dev/topics/migrations/) workflow as soon as the Django 1.7 has been released. 

Follow these steps to migrate the database:

1. Create the migration file for the app backend: `python manage.py schemamigration backend --auto`
2. Run the migration: `python manage.py migrate backend`