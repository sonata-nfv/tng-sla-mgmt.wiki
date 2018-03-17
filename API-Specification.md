## SLA Templates

Most of the APIs are described in the [5GTANGO Catalogue](https://github.com/sonata-nfv/tng-cat#usage). 
The ones related to the SLA Manager and implemented from the 5GTANGO Catalogue are the following:
* Upload a SLA Template to the Catalogue
* List of all available SLA Templates - allows to get all the generated SLA Templates
* List of all published SLA Templates - allows to get all the generated SLA Templates, that are published/available to the costumers
* List of all published SLA Templates per NS - allows to get all the generated SLA Templates that are published/available to the costumers, and are matched to a specific NS.
* Get SLA Template detailed information - GET a detailed description for a specific SLA Template
* Delete SLA Template - deletes a SLA Template from the Catalogue. This API is only allowed when the template status is is  unpublished and disabled.


Additional to those, the SLA Manager component supports two additional APIs in its own core. These are described below:   


| Action                | Method | Endpoint           |          Comment           | 
| ----                  | ---    | ------             | ------                     |
|Create a new template  | `POST` | `slas/templategeneration?uuid=<selected_uuid>&providerId=<providerId>&templateName=<templateName>&expireDate=<expireDate>` | Allows to create a new template based on a specific NS. It is "attached" to a specified Service Provider. |
|Modify an existing template  | `PUT` | `slas/templates?templateId=<templateId>` | Updates the template identified by TemplateId. |


## SLA Agreements

`to-do`