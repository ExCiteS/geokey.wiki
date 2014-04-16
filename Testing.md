We use [nose](https://github.com/nose-devs/nose/) and [coverage](http://nedbatchelder.com/code/coverage/) to run our tests.

To test the coverage run:

`coverage run manage.py test`

And create the coverage report:

`coverage html --include="/path/to/opencomap/*" --omit=*/migrations/*,*/tests/*`

The report can be found in the project root in the directory `htmlcov`