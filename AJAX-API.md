The following pages documents the API used for asynchronous request from the web-based administration interface.

Use of the API is be restricted as follows:

* The API shall accept requests only from same-origin web sites
* User authentication shall be accomplished using cookie-based session handling. Therefore always include access credentials with your request.
* All requests must be encoded as ‘application/json’
* All responses are encoded as ‘application/json’ if not stated otherwise

API endpoints:

* Projects
  * [Update a project](AJAX-API%3A-Update-a-Project)
  * [Delete a project](AJAX-API%3A-Delete-a-Project)
  * [Add a user to a usergroup](AJAX-API%3A-Add-user-to-user-group)
  * [Remove a user from a usergroup](AJAX-API%3A-Remove-user-from-a-user-group)
* Feature types
  * [Update a feature type](AJAX-API%3A-Update-a-FeatureType)
  * [Update a field](AJAX-API%3A-Update-a-Field)
  * [Add a lookup value to a field](AJAX-API%3A-Add-a-lookup-value-to-a-field)
  * [Remove a lookup value from a field](AJAX-API%3A-Remove-a-lookup-value-from-a-field)
* Views
  * [Update a view](AJAX-API%3A-Update-a-view)
  * [Delete a view](AJAX-API%3A-Delete-a-view)
  * [Add user to user group](AJAX-API%3A-Add-user-to-user-group-in-view)
  * [Remove user from a user group ](AJAX-API%3A-Remove-user-from-a-user-group-in-view)