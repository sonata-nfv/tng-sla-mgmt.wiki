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


| Action                | Method | curl               |          Comment           | 
| ----                  | ---    | ------             | ------                     |
|Create a new template  | `POST` | `curl "http://tng-sla-manager:8080/tng-sla-mgmt/slas/templategeneration?nsd_uuid=506dc453-3e83-4767-b26d-4a0d885768df&templateName=<the-given-template-name>&expireDate=<the-given-expiration-date>"` | Allows to create a new template based on a specific NS. It is "attached" to a specified Service Provider. |
|Modify an existing template  | `PUT` | `slas/templates?uuid=<sla-template-uuid>` | Updates the template identified by TemplateId. |


## SLA Agreements

`to-do`