## NS - SLA TEMPLATE 
During the SLA Template Generation, the SLA Manager creates and stores  correlations between the generated SLA Template and the corresponding Network Service (NS). The main reason is to keep track of which NS has an associated Template.
The ns-template correlations are stored into the SLA Manager's internal PostgreSQL Database, into the table `ns_template`

### NS-Template Correlation Example

```json
{
  "ns_template": [
    {
      "ns_uuid": "string",
      "sla_uuid": "string"
    }
  ]
}
```

## NSI - AGREEMENT - CUSTOMER
During the Network Service Instantiation, if the the process is succesfull, the SLA Manager creates and stores  correlations between the instantiated NS, tha Customer and the selected SLA. The selected SLA is the final Agreement between the Operator and the Customer, that defines the bussiness terms that will be monitored, based on metrics, and will be handled accordingly based on the associated policies (if there are any).
The ns-custumer-sla correlations are stored into the SLA Manager's internal PostgreSQL Database, into the table `cust_sla`

### NSI-Agreement-Customer Correlation  Example
```json
{
  "cust_sla": [
    {
      "ns_uuid": "5d053816-8f85-4dd1-a7ff-2e2265ec1eb2",
      "ns_name": "recursive-sonata",
      "sla_uuid": "5a053814-9khl-4ee3-a7ff-2e2265ec1eb2",
      "sla_name": "Gold",
      "sla_date": "2018-03-22T15:49:46.817+00:00",
      "sla_status": "active",
      "cust_uuid": "3b241101-e2bb-4255-8caf-4136c566a962",
      "cust_username": "3b241101-e2bb-4255-8caf-4136c566a962"
    },
    {
      "ns_uuid": "5d053816-8f85-4dd1-a7ff-2e2265ec1eb2",
      "ns_name": "recursive-sonata",
      "sla_uuid": "5a053814-9khl-4ee3-a7ff-2e2265ec1eb2",
      "sla_name": "Bronze",
      "sla_date": "2018-03-22T15:49:46.817+00:00",
      "sla_status": "active",
      "cust_uuid": "3b241101-e2bb-4255-8caf-4136c566a962",
      "cust_username": "3b241101-e2bb-4255-8caf-4136c566a962"
    }
  ]
}
```

