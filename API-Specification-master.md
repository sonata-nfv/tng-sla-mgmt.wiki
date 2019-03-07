### SLA Templates

|           Action          | HTTP Method |                  Endpoint               |  
| --------------------------| ----------- | --------------------------------------- |  
| Create a new SLA Template |    `POST`   | `curl -X POST -H "Content-type:application/x-www-form-urlencoded" -d "nsd_uuid=<>&guaranteeId=<>&templateName=<>&expireDate=<>&templateName=<>&provider_name=<>&service_licence_type=<>&allowed_service_instances=<>&service_licence_expiration_date=<>&service_licence_period=<>" http://localhost:8080/tng-sla-mgmt/api/slas/v1/templates` |  
| Get existing SLA Template |    `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/templates/` |  
| Get specific SLA Template based on uuid | `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/templates/{sla_uuid}` |  
| Delete a SLA Template     |    `DELETE` | `curl -X DELETE http://localhost:8080/tng-sla-mgmt/api/slas/v1/templates/{sla_uuid}` |  


### SLA Agreements

|           Action           | HTTP Method |                  Endpoint               |  
| -------------------------- | ----------- | --------------------------------------- |  
| Get existing Agreements| `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/agreements/` | 
| Get specific Agreement details based on uuid | `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/agreements/{sla_uuid}/{nsi_uuid}` |   
| Get Agreements per (instatiated) NS   | `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/agreements/service/{nsi_uuid}` |  
| Get Agreement guarantee terms| `GET`  | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/agreements/guarantee-terms/{sla_uuid}` |  
| Delete a SLA Agreement|    `DELETE` | `curl -X DELETE http://localhost:8080/tng-sla-mgmt/api/slas/v1/agreements/{nsi_uuid}` |  

### SLA Violations
|           Action           | HTTP Method |                  Endpoint            |  
| -------------------------- | ----------- | --------------------------------------- |  
| Get all violations | `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/violations/` | 
| Get a specific violation | `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/violations/{nsi_uuid}/{sla_uuid}`| 

### Licensing
|           Action           | HTTP Method |                  Endpoint            |  
| -------------------------- | ----------- | --------------------------------------- |  
| Get all Licenses | `GET`    | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/licenses/` | 
| Delete a License |    `DELETE` | `curl -X DELETE "Content-type:application/x-www-form-urlencoded" -d "sla_uuid=<>&cust_username=<>&ns_uuid=<>" http://localhost:8080/tng-sla-mgmt/api/slas/v1/licenses/}` |  
| Check if instantiation is allowed based on license status | `GET`| `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/licenses/status/{sla_uuid}/{ns_uuid}` | 
| API for buying a private license |    `POST`   | `curl -X POST -H "Content-type:application/x-www-form-urlencoded" -d "ns_uuid=<>&sla_uuid=<>&license_type=<>&license_exp_date=<>&license_period=<>&allowed_instances=<>" http://localhost:8080/tng-sla-mgmt/api/slas/v1/licenses/buy` |  

### SLA Management
|           Action          | HTTP Method |                  Endpoint              |  
| --------------------------| ----------- | --------------------------------------- |  
| Access a predefined list of Service Guarantees (SLOs)| `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/guaranteesList` |  
| Access a list with all the ns template correlations | `GET`  | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/services/templates/` |  
| Access a list with NS that have associated templates | `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/services/templates/true` |  
| Access a list with NS that do not have associated templates yet| `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/services/templates/false` |  
| Access a list with NS that have associated agreements| `GET`   | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/services/agreements/true` |  
| Access a list with NS that do not have associated agreements yet| `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/services/agreements/false`|  
| Check each micro-service’s availability/health | `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/ping`| 
| Delete cust-ns-sla correlation based on sla uuid| `DELETE` | `curl -X DELETE http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/agreements/{sla_uuid}` |  
| Access a list with NS deployment flavours | `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/deploymentflavours/{nsd_uuid}`|  
| Access deployment flavours information for specific NS and SLA | `GET` | `curl -H "Content-type:application/json" http://localhost:8080/tng-sla-mgmt/api/slas/v1/mgmt/deploymentflavours/{nsd_uuid}/{sla_uuid}`|  

Expected returned data for all the mentioned endpoint is:

* `HTTP` code `200` (`Ok`) 
* `HTTP` code `201` (`Created`) 
* `HTTP` code `400` (`Bad Request`)
* `HTTP` code `404` (`Not Found`)
