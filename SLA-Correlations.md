## NS - SLA TEMPLATE 
During the SLA Template Generation, the SLA Manager creates and stores  correlations between the generated SLA Template and the corresponding Network Service (NS). The main reason is to keep track of which NS has an associated Template.
The ns-template correlations are stored into the SLA Manager's internal PostgreSQL Database, into the table `ns_template`

## NSI - AGREEMENT - CUSTOMER
During the Network Service Instantiation, if the the process is succesfull, the SLA Manager creates and stores  correlations between the instantiated NS, tha Customer and the selected SLA. The selected SLA is the final Agreement between the Operator and the Customer, that defines the bussiness terms that will be monitored, based on metrics, and will be handled accordingly based on the associated policies (if there are any).
The ns-custumer-sla correlations are stored into the SLA Manager's internal PostgreSQL Database, into the table `cust_sla`
