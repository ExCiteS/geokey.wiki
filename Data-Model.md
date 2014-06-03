## Overview

![Data model overview](http://excites.github.io/opencommunitymaps/img/model.png)

Participatory mapping activities are organised into [projects](#project). Each project has a different objective and geographic extent. Users who are member of a project contribute perceptions or measurements of their environment to a project and access these contributions via views. 

Perceptions and measurements are contributed to a project using [observations](#observation). Each observation further has a [location](#location). That way different users can contribute different perceptions on the same location or continuous measurements can be collected for a certain location. Users can further add [comments](#comment) to observations and reply to comments.

Each observation has an [observation type](#observationtype) that describes which information the contributor is expected to provide with an observation of that observation type. Each observation type has a number of [fields](#field). For each field expected data types, accepted values and obligatoriness must be stated. Field itself is an abstract entity and is instantiated by [TextField](#textfield), [NumericField](#numericfield),  [DateTimeField](#datetimefield), [TrueFalseField](#truefalsefield) and [SingleLookupField](#singlelookupfield). A SingleLookupField additionally is assigned an arbitrary number of [LookupValues](#lookupvalue). Observation types are used to validate user inputs and to create forms for user interfaces. 

Data is accessed through [views](#view), which are subsets of all observations that were contributed to a project. Based on an observation type, a project administrator defines [rules](#rule) by which the subset of all observations in a project is created.

Users are granted permission to add, access, edit and delete data in a project using several user groups. First, each project has a number of users assigned that are administrators of the project. Project administrators are allowed to manage all other user groups including their users and permissions, create and manage observation types and field as well as views. 

All other users can be assigned to one of a projects [user groups](#usergroup). A user groups indicates if it's members are allowed to contribute data to the project. Further, each user group can be assigned to a view. The relation between user group and view defines if it's members can read, view or moderate the data accessible through the view.

In the following sections the model entities and their properties are discusses in detail. The model entities are grouped according to their apps.

## projects

### Project

Field name          | Type                    | Description
--------------------|-------------------------|------------
name                | varchar(100)            | The name of the project.
description         | text                    | A detailed description of the nature of the project. 
isprivate           | boolean                 | Indicates whether the Project can be accessed by the public or only by project members. Defaults to `False`. 
status              | char(20)                | The status of the project. Must be one of `active`, `inactive` or `deleted`
creator             | [User](#user)           | Reference to the User who created the project.
created_at          | DateTime                | Date and time, when the project was created.
admins              | List of [User](#user)   | A list of users that are administrators of the project.

## users

### User

Field name          | Type                    | Description
--------------------|-------------------------|------------
email               | email                   | The email address of the user. Is also the username througour the system.
display_name        | varchar(50)             | A display name chosen by the user.
is_active           | boolean                 | Indicates if the user is active.
date_joined         | DateTime                | The date the user registered to the platform.

### UserGroup

Field name          | Type                    | Description
--------------------|-------------------------|------------
name                | varchar(100)            | The name of the user group.
description         | text                    | A detailed description of the nature of the user group.
users               | [User](#user)           | A set of users that are members of this group. 
project             | [Project](#project)     | A reference to the project this user group is assigned to.
can_contribute      | boolean                 | Indicates if the members of the user group can contribute to the project.

### ViewUserGroup

Defines the relation between a [user group](#usergroup) and a [view](#view). User to grant members of the user group permissions on the view. 

Field name          | Type                    | Description
--------------------|-------------------------|------------
usergroup           | [UserGroup](#usergroup) | Reference to the user group of the relation
view                | [View](#view)           | Reference to the view of the relation
can_moderate        | boolean                 | Indicates if members of the group can moderate data in the view.
can_read            | boolean                 | Indicates if members of the group can read data in the view.
can_view            | boolean                 | Indicates if members of the group can view data in the view.

## observationtypes

### ObservationType

Field name          | Type                    | Description
--------------------|-------------------------|------------
id                  | integer                 | A unique identifier for a observation type. 
name                | varchar(100)            | The name of the observation type.
description         | text                    | The detailed description of the nature of the observation type. 
status              | integer                 | The status of the feature type. Must be one of `active` or `inactive`.
project             | [Project](#project)  | Reference to the project this observation type is assigned to.

### Field

Field name          | Type           | Description
--------------------|----------------|------------
id                  | integer        | A unique identifier for a field.    
name                | varchar(100)   | The name of the field.
key                 | varchar(30)    | A key for the field, consisting of alphanumerical values. This key will the key of the key-value pairs stored with an observation in the `hstore`. Also the key will identify the field in API responses. 
description         |  text          | The detailed description of the nature of the field.    
status              |  integer       | The status of the Field. Must be one of `active` or `inactive`.
required            |  Boolean       | Indicates whether the field is required, i.e. a user has to provide a value for the field when adding a new observation.   
observationtype     | [ObservationType](#observationtype)   |  Reference to the FeatureType in which the Field is used. 

#### TextField

**No additional properties to [Field](Data-Model#field).**

#### NumericField

Defines a field for numeric input.

Field name          | Type           | Description
--------------------|----------------|------------
minval              |  float         |  Optional. Minimum value for the input.   
maxval              |  float         |  Optional. Maximum value for the input.

#### DateTimeField

Defines a field for date and time input.

**No additional properties to [Field](Data-Model#field).**

#### TrueFalseField

**No additional properties to [Field](Data-Model#field).**

#### LookupField

**No additional properties to [Field](Data-Model#field).**

### LookupValue

Defines a single accepted value for a LookupField.

**Properties**

Field name          | Type           | Description
--------------------|----------------|------------
id                  |  integer       |  A unique identifier for a LookupValue   
value               |  varchar(100)  |  The value of the Lookup.   
field               |  [LookupField](#lookupfield)   |  A reference to the LookupField. 

## dataviews

### View

Field name  | Type          | Description
------------|---------------|------------
id          |  integer      |  A unique identifier for the view.    
name        |  varchar(100) |  The name of the View.   
description |  text         |  The detailed description of the nature of the Observation.    
project     |  [Project](#project)      |  Reference to the parent Project of the View.   
status      |  char(20)      |  The status of the view. Must be one of `active` or `deleted`.   
creator     |  [User](Data-Model#user)         |  Reference to the User who created the View.   
created_at  |  Timestamp    |  Date and time, when the View was created.

### ViewGroup

Field name | Type         | Description
-----------|--------------|------------
id         | integer      | A unique identifier for the view group.
name        | varchar(100) |  The name of the view group.   
description | text         |  The detailed description of the nature of the view group. 
can_edit   | boolean      | If `True` the members of this group are permitted to edit existing Features and Observations of the View. 
can_read   | boolean      | If `True` the members of this group are permitted to access the data and download in machine readable formats — such as JSON, XML or CSV.
can_view   | boolean      | If `True` the members of this group are permitted to access pre-rendered maps of the data through a web-compliant image format (e.g.; PNG, JPEG)  — for instance using a tile map service.
view       | [View](#view) | Reference to the view the group is assigned to.

## contributions

### Location

Field name   | Type           | Description
-------------|----------------|------------
id           |  integer       | A unique identifier for the location.
name         |  varchar(100)  | The name of the location.   
description  |  text          | The detailed description of the nature of the location.
geometry     |  Geometry      | The geographic representation of the locationMust be set in ESPG:4326.   
project      | [Project](#project)       |  Reference to the Project to which the location has been contributed to.   
status       |  char(20)       |  The status of the location. Must be one of `active`, `inactive`, `review`.
creator      |  [User](#user)          |  Reference to the User who created the Feature.   
created_at   |  Timestamp     |  Date and time, when the Feature was created. 

### Observation

Field name | Type         | Description
-----------|--------------|------------
id         |  integer     |  A unique identifier for a Observation.    
data       |  Dictionary  |  Key-value-pairs characterising the Observation. Mandatory keys and allowed data type and value ranges are defined through the FeatureType of the parent Feature.   
feature    |  [Location](#location) |  Reference to the Location of the Observation.   
observationtype | [ObservationType](#observationtype) | The observationtype against which the observation is validated. 
status     |  char(20)    |  The status of the observation. Must be one of `active`, `inactive`, `review`, `deleted`.
creator    |  [User](Data-Model#user)        |  Reference to the User who created the Feature.   
created_at |  Timestamp   |  Date and time, when the Feature was created.

### Comment

Field name | Type         | Description
-----------|--------------|------------
id         | integer     |  A unique identifier for a Comment.    
text       | text        |  The content of the Comment.   
respondsto | [Comment](#comment)     |  Optional. Reference to the original Comment of this Comment is a response to another one.    
commentto  | [Observation](#observation)  |  Reference to either the Feature or the Observation to which the Comment is related.   
status     |  Boolean     |  The status of the project. Must be one of Active or Deleted.   
creator    |  [User](#user)        |  Reference to the User who created the Feature.   
created_at |  Timestamp   |  Date and time, when the Feature was created.   