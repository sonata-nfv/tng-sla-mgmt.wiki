## SLA Templates RestAPIs

Most of the APIs are described in the [5GTANGO Catalogue](https://github.com/sonata-nfv/tng-cat#usage). 
The ones related to the SLA Manager and implemented from the 5GTANGO Catalogue are the following:
* Upload a SLA Template to the Catalogue
* List of all available SLA Templates - allows to get all the generated SLA Templates
* List of all published SLA Templates - allows to get all the generated SLA Templates, that are published/available to the costumers
* List of all published SLA Templates per NS - allows to get all the generated SLA Templates that are published/available to the costumers, and are matched to a specific NS.
* Get SLA Template detailed information - GET a detailed description for a specific SLA Template
* Delete SLA Template - deletes a SLA Template from the Catalogue. This API is only allowed when the template status is is  unpublished and disabled.

More details for these APIs can be found at [here](https://github.com/sonata-nfv/tng-cat#usage).


Additional to those, the SLA Manager component supports two additional APIs in its own core. These are described below:   


| Action                         | Method | curl               |          Comment           | 
| ----                           | ---    | ------             | ------                     |
|Create a new template           | `POST` | `curl "http://localhost:8080/tng-sla-mgmt/api/v3/slas/templategeneration?nsd_uuid=<>&templateName=<>&expireDate=<>"`| Allows to create a new template based on a specific NS. It is "attached" to a specified Service Provider.                                       |
|Edit an existing template       | `PUT`  | `curl "http://localhost:8080/tng-sla-mgmt/api/v3/slas/modify/templates?uuid=<>&field=<>&old_value=<>&value=<>"`             | Updates the template identified by the sla template id (uuid) by editing specific fields in the template                                        |
|Modify an existing template     | `PUT`  | `curl "http://localhost:8080/tng-sla-mgmt/api/v3/slas/modify/templates/customize?uuid=<>&objectives=[]&slo_value=[]&slo_definition=[]&slo_unit=[]&metric=[]&expression=[]&expression_unit=[]&rate=[]&parameter_name=[]&parameter_value=[]&parameter_definition=[]&parameter_unit=[]"`  | Updates the template identified by the sla template id (uuid) by adding new objectives in the template            |
