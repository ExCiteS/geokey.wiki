This document provides an overview on how the application [code is structured into directories](#directory-structure) and how [apps are structured internally](#application-components). 

## Directory Structure

### core

The core module provides a set of components that are applied across various parts of the system. 

- **urls:** Django's root URLconf. Provides switches to specialised endpoints for the platform, such as administration interface, the AJAX API and OAuth components.
- **ajax:** URLconf for AJAX API endpoints.
- **admin:** URLconf for administration interface endpoints.
- **decorators:** Python decorators implementing exception handling for HTTP requests.
- **settings:** Directory containing settings for development, testing and production environments

### static

Static JavaScript, CSS files and frameworks used in the administration interface.
- **lib:** All front-end libraries on which the administration interface depends. Currently includes:
  - [Twitter Bootstrap 3.0.0](http://getbootstrap.com/)
  - [jQuery 1.10.1](http://jquery.com/)
  - [Modernizr 2.6.2](http://modernizr.com/)
  - [Leaflet](http://leafletjs.com/)
- **ccs**: Costum CSS. Partly overrides Bootstrap's defaults.
- **img**: Images used in the interface
- **js**: JavaScript used in the interface.

### templates

HTML templates for the administration interface.

### projects

Django app for projects. See [apps section](#apps) for details. 

### observationtypes

Django app to define observation types including fields. See [apps section](#apps) for details. 

### dataviews

Django app to define views, their rules and user groups . See [apps section](#apps) for details. 

### contributions

Django app for locations and observations that are contributed by users. See [apps section](#apps) for details. 

### users

Contains views for registering login and logout of users and API endpoints for user searches.

## Application Components

Each app is made up of the following components.

- **base:** Definitions for lists and dictionaries shared across an app, e.g. accepted status types for a model instance.
- **forms:** [Form field definitions](https://docs.djangoproject.com/en/dev/topics/forms/) for creating new model instances.
- **manager:** [Django managers](https://docs.djangoproject.com/en/dev/topics/db/managers/), which provide access to model instances of the app.
- **models:** Model definitions.
- **serializers:** [Django Rest Framework](http://www.django-rest-framework.org/) serialisers for model instances used to validate updates and serialise objects in APIs.
- **views:** [Django class-based views](https://docs.djangoproject.com/en/1.3/ref/class-based-views/) for the app.
- **tests:** Unit and integration tests for the app.
