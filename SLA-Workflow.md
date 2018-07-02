In order for a network service to be deployed in the service provider’s infrastructure, several steps should be done with regards to the performance estimation and the required quality, that should be agreed in the final SLA Agreement.   

While there are several SLAs that can be potentially managed between diﬀerent actors, the SLA Manager of 5GTANGO primarily focuses on the interaction between the .  

### Definition of SLA Templates

*  STEP 1: Check if there is a NS in the 5GTANGO Catalogue. The oparator may define many SLA Templates per Network Service. Each Template should have a different 
name or/and diffrent version. 
*  STEP 2: Select the desired NS (get the appropriate ns_uuid) in which an SLA Template will be applied.
*  STEP 3: Create an SLA Template by specifying:
    *  a template name
	*  a template expiration date
	*  a guarantee id - refers to an id from a defined list of service level guarantees. The oparator may select one (at least) or more guarantees.
*  STEP 4: The SLA Template is cretated. The correlation between the NS and the SLA Template is stored in the SLA Manager's database and available through the Management API endpoints

### NS Instantiation & definition of associated SLA

*  STEP 5: When the SLA Manager receives a message in the RabbitMQ that defines a succesfull instantiated NS (status='READY'), a correlation between instantiated NS - customer - selected SLA is created.
*  STEP 6: The SLA Agreement is available and stored in the SLA Manager's database.

### NS monitoring and SLA violation alert

*  STEP 7: Once an SLA in attached to an instantiated NS, the SLA Manager is responsible to send to the Monitoring Manager some rules to monitor appropriate the metrics guaranteed in the SLA.
*  STEP 8: When a metric exceed the defined rule, the SLA Manager consumes the appropriate message from the Monitoring Manager.
*  STEP 9: If a metric is exceeded the SLA Manager make an alert to RabbitMQ ( topic: `slas.tng.sla.violation` ) that indicates which SLA was violated, when and which reason caused the metric to fail.

###  NS termination & removal of associated SLA

*  STEP 10: Once a NS is terminated, all the associated SLA (the agreements, not the templates) are removed from the SLA Manager's database. In addition, the Monitoring Manager gets informed, in order to
stop monitoring the metrics for the SLA that is associated to the terminated NS.

![SLA FLOW](images/SLA_FLOW-Y1.jpg)
 