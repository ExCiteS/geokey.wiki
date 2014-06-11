Generally speaking, there are two classes of projects:

* A **public project** is accessible to anyone.
* A **private project** is accessible to project administrators and any user that is member of one of the project's user groups.

Each project has a number of views that are used to access data. Again, there are two types of views:

* A **public view** is accessible to anyone who has access to the project.
* A **private view** is only accessible to project administrators and any user that is member of one of the user groups that are assigned to that specific view.

#### Exceptions for granting access to a project

* A public project that has no public views is not accessible to
  * Anonymous users.
  * Members of user groups that have no moderation or contribution permission in the project and are not assigned to any of the views.
  * Registered users who are not assigned to any of the user groups in that project.
* A public project that has no public views is not accessible to
  * Members of user groups that have no moderation or contribution permission in the project and are not assigned to any of the views.

**See the following table for clarification.**


                | Public project<br>no public views | Public project<br>at least one public view | Private project<br>no public views | Private project<br>at least one public view
----------------|:--------------:|:--------------:|:--------------:|:--------------:
Admin | yes | yes | yes | yes
Contributor / Moderator | yes | yes | yes | yes
Member of a user group, which is assigned to at least one view | yes | yes | yes | yes
Member of a user group, which is assigned to none of the views | no | yes | no | yes
Registered user, who is not assigned to the project / Anonymous user | no | yes | no | no