## Overview

Participatory mapping activities are organised into [projects](#project). Each project has a different objective and geographic extent. Users who are members of a project contribute perceptions or measurements of their environment to a project. A project has two [user groups](#usergroup): Administrators and contributors.

Each mapped perception or measurement consists of a [location]() and an [observation]() with a number of attributes describing the perception or measurement. In order to allow for time series measurements or a continuous series of perception mappings at a single location, the location and observation are separate entities in the data model. Users can further add [comments]() to observations and reply to comments.

Each observation has an [observation type]() that describes which information the contributor is expected to provide with an observation of that observation type. Each observation type has a number of [fields](). For each field expected data types, accepted values and obligatoriness must be stated. Field itself is an abstract entity and is instantiated by [TextField](), [NumericField](),  [DateTimeField](), [TrueFalseField]() and [LookupField](). A LookupField additionally is assigned an arbitrary number of [LookupValues](). Observation types are used to validate user inputs and to create forms for user interfaces. 

Data is accessed through [views](), which are subsets of all observations that were contributed to a project. A view is defined as a query set that filters available observations for certain attribute values. A number of [ViewGroups]() is assigned to a view granting its users access to the subset of observations.

In the following sections the model entities and their properties are discusses in detail. The model entities are grouped according to their apps.

## projects

### project

Field name          | Type                    | Description
--------------------|-------------------------|------------
id                  | integer                 | A unique identifier for a project. 
name                | varchar(100)            | The name of the project.
description         | text                    | A detailed description of the nature of the project. 
isprivate           | boolean                 | Indicates whether the Project can be accessed by the public or only by project members. Defaults to `False`. 
everyonecontributes | boolean                 | Indicates whether all registered users of a system can contribute data to the project. If `False` only members of the ProjectContributorGroup or the ProjectAdministratorGroup can contribute data to the project. Defaults to `True`.
status              | char(20)                | The status of the project. Must be one of `active`, `inactive` or `deleted`
creator             | [User](#user)           | Reference to the User who created the project.
created_at          | DateTime                | Date and time, when the project was created.
admins              | [UserGroup](#usergroup) | The administrators user group.
contributors        | [UserGroup](#usergroup) | The contributors user group.

### usergroup

Field name          | Type                    | Description
--------------------|-------------------------|------------
id                  | integer                 | A unique identifier for a project. 
name                | varchar(100)            | The name of the user group, either _administrators_ or _contributors_.
users               | [User](#user)           | A set of users that are members of this group. 

## observationtypes

### observationtype

Field name          | Type                    | Description
--------------------|-------------------------|------------
id                  | integer                 | A unique identifier for a feature type. 
name                | varchar(100)            | The name of the feature type.
description         | text                    | The detailed description of the nature of the feature type. 
status              | integer                 | The status of the feature type. Must be one of `1` - Active or `2` - Inactive. A FeatureType cannot be deleted as existing features may rely on its definition. The Incative status indicates that the FeatureType is not visible from the list of available feature types in a project.
creator             | [User](Data-Model#user) | Reference to the User who created the project.
created_at          | DateTime                | Date and time, when the project was created.
project             | [Project](Data-Model#project)  | Reference to the Project this FeatureType is assigned.

### field

## contributions


## views