The system consists of several layers, each addressing different tasks. 

## Backend

Find the code in `opencomap/app/backend/`

The of the platform core is the **backend**  that combines the _model_ and the _authorisation_ modules. 

All other modules of the system that provide different service to the end-user are required to be built on top of the backend as it lays out the model including integrity testing and authorisation of users to access model entities. 

### Model

Find the code in `opencomap/app/backend/models`

The model is the bottom tier of the system. Being based on Django's abstract model classes, it defines the [data model](Data-Model) and data structure of the whole application. Through the model records are stored to and retrieved from the database and integrity tests are performed while creating and altering data. The model classes are not responsible for authorising users for access to certain model entities; this is the authorization module's responsibility. 

* **Decorators:** Contains [Python decorators](https://wiki.python.org/moin/PythonDecorators), which are applied to wrap methods with re-occurring functionality.

  * `check_status` is applied in update methods of model classes to check if an accepted status type has been passed to the method.

### Authorization

Find the code in `opencomap/app/backend/authorization`

The authorisation module authorises users to access certain data and to perform tasks on the data. For instance, the module regulates which users can access which projects and its components (views, feature types, fields, etc.) and which users can create and alter the project and its components. 

A project is accessible to a user if the project is a public project, or if the user is either member if the administrators, contributors user group or has access to at least one of the views. Projects and is components can only be altered by the members of the project administrators group.

The module currently consists of three sub-modules. The modules and its methods are described as follows:

* **projects**: 
  * Returns either a list of projects or a single project.
  * Creates, updates and deletes projects.
  * Adds and removes users from either the administrators or contributors group.

* **featuretypes**:
  * Returns a list of feature types or a single feature type.
  * Creates and updates feature types.
  * Returns a list of fields or single field.
  * Creates and updates fields of feature types.
  * Adds or removes lookup values to and from lookup fields.

* **views**:
  * Returns a list of view for a project or a single view.
  * Creates new views
  * Updates an existing view
  * Deletes an existing view
  * Creates new user groups for the view
  * Updates existing user groups of the view
  * Returns an existing user group of the view
  * Adds users to a user group of the view
  * Removes users from a user group of the view

Furthermore, you can find general helper functionality, which is used in the backend modules.

* **Decorators:** Contains [Python decorators](https://wiki.python.org/moin/PythonDecorators), which are applied to wrap methods with re-occurring functionality.
  * `check_admin`: Checks if the user that has called the method is an administrator of the given project and therefore eligible to alter the project.

## Applications

On top of the back-end applications that expose functionality to the user -- e.g, through API or web-based interfaces -- can be implemented. 

Currently, there a three application built on top of the backend:

1. A web-based administration interface
2. An AJAX API that is applied by the web-based administration interface to manage the platform.
3. A public API that can be applied by third-party applications to work with the platform.

### Web-based administration interface

Find the code in `opencomap/app/admin`

#### Views

Views process calls to URLs and responds to the calls using the [admin templates](#templates). Each view interacts with its corresponding authorisation module to retrieve and store data. 

#### Templates

HTML templates that are used to render the administration interface.

#### Static

All static CSS, JavaScript and image files used in the administration interface. 

Contains the following:

* **lib:** All front-end libraries on which the administration interface depends. Currently includes:
  * [Twitter Bootstrap 3.0.0](http://getbootstrap.com/)
  * [jQuery 1.10.1](http://jquery.com/)
  * [Modernizr 2.6.2](http://modernizr.com/)
  * [Leaflet](http://leafletjs.com/)
* **ccs**: Costum CSS. Partly overrides Bootstrap's defaults.
* **img**: Images used in the interface
* **js**: JavaScript used in the interface. Currently includes:
  * _admin.control.ajax.js_: Wrapper for AJAX requests to the AJAX API
  * _admin.ui.descriptioneditor.js_: Handles editing of descriptions on top of pages.
  * _admin.ui.field.js_: Handles everything related to editing fields. Currently only includes editing and saving minimum and maximum values of numeric fields.
  * _admin.ui.field.lookup.js_: Handles adding and removing accepted values to lookup fields.
  * _admin.ui.forms.validate.js_: Validates form inputs before submitting.
  * _admin.ui.maps.js_: Everything related to maps. Currently only creates the blank map. 
  * _admin.ui.messages.js_: Displays error and success messages.
  * _admin.ui.project.usergroups.js_: Handles switch of `everyonecancontribute` option.
  * _admin.ui.updater.js_: Updates projects, feature types, fields and views. 
  * _admin.ui.usergroup.js_: Handles adding and removing users to and from user groups. 
  * _admin.ui.view.usergroups.js_: Updates the permissions of a view user group.
#### Libs

### AJAX API 

Find the code in `opencomap/app/ajaxapi`

### Public API

Find the code in `opencomap/app/publicapi`