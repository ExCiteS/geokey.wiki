# Overview

Participatory mapping activities are organised into Projects. Each Project has a different objective and geographic extent. Users who are members of a Project contribute perceptions or measurements of their environment to a Project. 

Each mapped perception or measurement has a location and a number of attributes describing the perception or measurement. In order to allow for time series measurements or a continuous series of perception mappings at a single location, the location and perceptions or measurements are separate entities in the data model. The location along with additional information is stored in a Feature that, in turn, can have an arbitrary number of Observations, which store perceptions and measurements. 

Each Feature has a FeatureType that describe which information a contributing user is expected to provide with an Obersavtion of that FeatureType. Each FeatureType has a number of Fields. For each Field expected data types, accepted values and obligatoriness must be stated. Field itself is an abstract entity and is instantiated by TextField, NumericField,  DateTimeField, TrueFalseField and LookupField. A LookupField additionally is assigned an arbitrary number of LookupValues. FeatureTypes are used to validate user inputs on Observations and to create forms for user interfaces. 

Access to view and manage data is provided using Views, which are subsets of all Features and  Observations that were contributed to a project. A View is defined as a query set that filters available Features and Observations for certain FeatureTypes and attribute values of the Observations. 

To both Projects and Views an arbitrary number of UserGroups is assigned that define which users can access, view or edit data. 

Users can further add Comments to both Features and Observations and reply to comments.

In the following sections all entities are discussed in detail along with an description of entity properties.

# User 

A registered user on the platform, who performs certain actions. The platform uses the default user model as provided by the Django framework. For further information refer to [official Django documentation](https://docs.djangoproject.com/en/dev/ref/contrib/auth/#user). 

# UserGroup

A UserGroup grants certain rights to its members. UserGroup is an abstract entity and instantiated by ProjectAdminGroup, ProjectContributorGroup or ViewUserGroup.

**Properties**
dog | bird | cat
----|------|----
foo | foo  | foo
bar | bar  | bar
baz | baz  | baz