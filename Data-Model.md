## Overview

Participatory mapping activities are organised into Projects. Each Project has a different objective and geographic extent. Users who are members of a Project contribute perceptions or measurements of their environment to a Project. 

Each mapped perception or measurement has a location and a number of attributes describing the perception or measurement. In order to allow for time series measurements or a continuous series of perception mappings at a single location, the location and perceptions or measurements are separate entities in the data model. The location along with additional information is stored in a Feature that, in turn, can have an arbitrary number of Observations, which store perceptions and measurements. 

Each Feature has a FeatureType that describe which information a contributing user is expected to provide with an Obersavtion of that FeatureType. Each FeatureType has a number of Fields. For each Field expected data types, accepted values and obligatoriness must be stated. Field itself is an abstract entity and is instantiated by TextField, NumericField,  DateTimeField, TrueFalseField and LookupField. A LookupField additionally is assigned an arbitrary number of LookupValues. FeatureTypes are used to validate user inputs on Observations and to create forms for user interfaces. 

Access to view and manage data is provided using Views, which are subsets of all Features and  Observations that were contributed to a project. A View is defined as a query set that filters available Features and Observations for certain FeatureTypes and attribute values of the Observations. 

To both Projects and Views an arbitrary number of UserGroups is assigned that define which users can access, view or edit data. 

Users can further add Comments to both Features and Observations and reply to comments.

In the following sections all entities are discussed in detail along with an description of entity properties.

## User 

A registered user on the platform, who performs certain actions. The platform uses the default user model as provided by the Django framework. For further information refer to [official Django documentation](https://docs.djangoproject.com/en/dev/ref/contrib/auth/#user). 

## UserGroup

A UserGroup grants certain rights to its members. UserGroup is an abstract entity and instantiated by [ProjectAdminGroup](Data-Model#projectadmingroup), [ProjectContributorGroup](Data-Model#projectcontributorgroup) or [ViewUserGroup](Data-Model#viewusergroup).

**Properties**

Field name | Type         | Description
-----------|--------------|------------
id         | integer      | A unique identifier for the UserGroup.
name       | varchar(100) | The name of the UserGroup.
users      | [User](Data-Model#user)[]       | A set of Users that are member of the Group.

### ProjectAdminGroup

Grants administration permissions for a Project to the members of this group. Members can therefore alter name, description and status of a Project, add and edit Views as well as manage contributed data. By default the creator of a project is automatically added to this group. 

**Properties**

Field name | Type                           | Description
-----------|--------------------------------|------------
project    | [Project](Data-Model#project) | Reference to the Project this group is assigned. 

### ProjectContributorGroup

Grants contribution permissions for a Project to the members of this group. Members are therefore allowed to add new Features and Observations to the Project. By default this group has no Users. 

**Properties**

Field name | Type                           | Description
-----------|--------------------------------|------------
project    | [Project](Data-Model#project)  | Reference to the Project this group is assigned.

### ViewGroup

A ViewGroup is an instance of a UserGroup that grants permissions to its members to work with a View.

**Properties**

Field name | Type         | Description
-----------|--------------|------------
can_admin  | Bool         | If `True` the members of this group are permitted to administer the View, i.e. changing names and descriptions as well as defining new or altering existing Filters for the View. Permissions further include all of the following.
can_edit   | Bool         | If `True` the members of this group are permitted to edit existing Features and Observations of the View. 
can_read   | Bool         | If `True` the members of this group are permitted to access the data and download in machine readable formats — such as JSON, XML or CSV.
can_view   | Bool         | If `True` the members of this group are permitted to access pre-rendered maps of the data through a web-compliant image format (e.g.; PNG, JPEG)  — for instance using a tile map service.
view       | [View](Data-Model#view) | Reference to the view the group is assigned to.

## Project

Participatory mapping activities are organised into Projects. Each Project has a different objective and geographic extent. 

**Properties**

Field name          | Type         | Description
--------------------|--------------|------------
id                  | integer      | A unique identifier for a project. 
name                | varchar(100) | **Optional.** The detailed description of the nature of the project. 
isprivate           | Bool         | Indicates whether the Project can be accessed by the public or only by project members. Defaults to `False`. 
everyonecontributes | Bool         | Indicates whether all registered users of a system can contribute data to the project. If `False` only members of the ProjectContributorGroup or the ProjectAdministratorGroup can contribute data to the project. Defaults to `True`.
status              | integer      | The status of the project. Must be one of `0` - Active, `1` - Inactive, `4` - Deleted.
creator             | [User](Data-Model#user) | Reference to the User who created the project.
created_at          | DateTime     | Date and time, when the project was created.

## FeatureType

Within each Project a number of FeatureTypes is defined, which are used to describe which information information a contributing user is expected to provide. FeatureTypes are used to validate user inputs on Observations and to create forms for user interfaces. 

**Properties**

Field name          | Type                    | Description
--------------------|-------------------------|------------
id                  | integer                 | A unique identifier for a feature type. 
name                | varchar(100)            | The name of the feature type.
description         | text                    | The detailed description of the nature of the feature type. 
status              | integer                 | The status of the feature type. Must be one of `1` - Active or `2` - Inactive. A FeatureType cannot be deleted as existing features may rely on its definition. The Incative status indicates that the FeatureType is not visible from the list of available feature types in a project.
creator             | [User](Data-Model#user) | Reference to the User who created the project.
created_at          | DateTime                | Date and time, when the project was created.
project             | [Project](Data-Model#project)  | Reference to the Project this FeatureType is assigned.

## Field 

Defines data types and expected values of the Field of a *FeatureType*. *Field* is an abstract entity and is instantiated by the following *TextField*, *NumericField*, *DateTimeField*, *TrueFalseField* and *LookupField*.

**Properties**

Field name          | Type           | Description
--------------------|----------------|------------
id                  |  integer       |  A unique identifier for a field.    
name                |  varchar(100)  |  The name of the field.
key                 | varchar(30)    | A key for the field, consisting of alphanumerical values. This key will the key of the key-value pairs stored with an observation in the `hstore`. Also the key will identify the field in API responses. 
description         |  text          |  The detailed description of the nature of the field.    
status              |  integer       |  The status of the Field. Must be one of `0` - Active or `1` - Inactive. A field cannot be deleted as existing Features may rely on its definition. A Retired status indicates that the Field is not visible from the list of available Fields in a FeatureType.   
required            |  Boolean       |  Indicates whether the field is required, i.e. a user has to provide a value for the field when adding a new Observation.   
featuretype         |  [FeatureType](Data-Model#featuretype)   |  Reference to the FeatureType in which the Field is used. 

### TextField

Defines a field for text input.

**No additional properties to [Field](Data-Model#field).**

### NumericField

Defines a field for numeric input.

Field name          | Type           | Description
--------------------|----------------|------------
minval              |  float         |  Optional. Minimum value for the input.   
maxval              |  float         |  Optional. Maximum value for the input.

### DateTimeField

Defines a field for date and time input.

**No additional properties to [Field](Data-Model#field).**

### TrueFalseField

Defines a field that accepts `True` or `False` state as input.  Should be represented as a Checkbox in the user interface.

**No additional properties to [Field](Data-Model#field).**

### LookupField

Defines a field that accepts a pre-defined list of values as input. Accepted values are defined as a list of *LookupValues*. Should be represented as a drop-down list in the user interface.

**No additional properties to [Field](Data-Model#field).**

### LookupValue

Defines a single accepted value for a *LookupField*.

**Properties**

Field name          | Type           | Description
--------------------|----------------|------------
id                  |  integer       |  A unique identifier for a LookupValue   
value               |  varchar(100)  |  The value of the Lookup.   
field               |  [LookupField](Data-Model#lookupfield)   |  A reference to the LookupField. 


## Feature

A feature represents a location at which one or more [Observations](Data-Model#observation) have been contributed.

**Properties**

Field name   | Type           | Description
-------------|----------------|------------
id           |  integer       |  A unique identifier for a Feature.    
name         |  varchar(100)  |  The name of the Feature.   
description  |  text          |  Optional. The detailed description of the nature of the Feature.    
geometry     |  Geometry      |  Location and shape of the Feature. Must be set in ESPG:4326.   
project      |  [Project](Data-Model#project)       |  Reference to the Project to which the Feature has been contributed to.   
featuretype  |  [FeatureType](Data-Model#featuretype)   |  Reference to the FeatureType of the Feature.   
status       |  integer       |  The status of the feature. Must be one of `0` - Active, `1` - Inactive, `2` - Review.
creator      |  [User](Data-Model#user)          |  Reference to the User who created the Feature.   
created_at   |  Timestamp     |  Date and time, when the Feature was created. 

## Observation

An [Observation](Data-Model#observation)  stores a subjective perception or measurement at a certain location ([Feature](Data-Model#feature) ).

**Properties**

Field name | Type         | Description
-----------|--------------|------------
id         |  integer     |  A unique identifier for a Observation.    
data       |  Dictionary  |  Key-value-pairs characterising the Observation. Mandatory keys and allowed data type and value ranges are defined through the FeatureType of the parent Feature.   
feature    |  [Feature](Data-Model#feature)     |  Reference to the Feature of the Observation.   
status     |  integer     |  The status of the observation. Must be one of `0` - Active, `1` - Inactive, `2` - Review.
creator    |  [User](Data-Model#user)        |  Reference to the User who created the Feature.   
created_at |  Timestamp   |  Date and time, when the Feature was created.

## Comment

[Users](Data-Model#user) can comment on [Features](Data-Model#feature) and [Observations](Data-Model#observation) to discuss issues. In order to foster discussions [User](Data-Model#user) can further comment on comments. 

**Properties**

Field name | Type         | Description
-----------|--------------|------------
id         |  integer     |  A unique identifier for a Comment.    
text       |  text        |  The content of the Comment.   
respondsto |  [Comment](Data-Model#comment)     |  Optional. Reference to the original Comment of this Comment is a response to another one.    
commentto  |  [Feature](Data-Model#feature)/[Observation](Data-Model#observation)  |  Reference to either the Feature or the Observation to which the Comment is related.   
status     |  Boolean     |  The status of the project. Must be one of Active or Deleted.   
creator    |  [User](Data-Model#user)        |  Reference to the User who created the Feature.   
created_at |  Timestamp   |  Date and time, when the Feature was created.   

## View

A *View* provides access to a subset of all *Features* contributed to a [Project](Data-Model#project) and its [Observations](Data-Model#observation). Query sets, which define a [View](Data-Model#view) are created by selecting which [FeatureTypes](Data-Model#featuretype) are added to the [View](Data-Model#view) and by defining filtering rules to select corresponding [Observations](Data-Model#observation). 

**Properties**

Field name  | Type          | Description
------------|---------------|------------
id          |  integer      |  A unique identifier for a View.    
name        |  varchar(100) |  The name of the View.   
description |  text         |  Optional. The detailed description of the nature of the Observation.    
project     |  [Project](Data-Model#project)      |  Reference to the parent Project of the View.   
status      |  integer      |  The status of the project. Must be one of Active or Deleted.   
creator     |  [User](Data-Model#user)         |  Reference to the User who created the View.   
created_at  |  Timestamp    |  Date and time, when the View was created.