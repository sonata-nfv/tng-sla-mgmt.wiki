# SLA Templates

## Overview

An SLA template descriptor incorporates metrics such as specific objectives or quality attributes, parameters as well as expressions (i.e., rules) between parameters.
The proposed YAML schema, based on WS-Agreement specification, aims to specify the main building blocks of an SLA template, including sla information, the corresponding Network Service information,
as well as guarantee terms information.

## SLA Descriptor Schema

The detailed SLAD schema and examples can be found [here](https://github.com/sonata-nfv/tng-schema/tree/master/sla-template-descriptor).    
The main SLA Templates building block of the reference model are the following: 

* root block - contains general information    
    *  descriptor_schema
	*  name
	*  vendor
	*  version
	*  author
	*  description
*  sla_template - contains detailed information for the specific SLA Template
    *  template_name
    *  offer_date
    *  expiration_date
    *  provider_name
    *  template_initiator
*  service - contains detailed information for the linked Network Service
    *  ns_uuid
    *  ns_vendor
    *  ns_name
    *  ns_version
*  guaranteeTerms - contains detailed information for the sla guarantee terms
    *  guaranteeID
    *  guarantee_name
    *  guarantee_threshold
    *  guarantee_operator
    *  guarantee_unit
    *  guarantee_period
    *  guarantee_definition
    *  guarantee_service_level
    *  target_slo
        *  target_kpi
	*  target_value
	*  target_operator
        *  target_duration
        *  target_period
        *  target_service_level
*  licences- contains licensing information for the service included in the SLA
    *  service_based
        *  service_licence_type
        *  service_licence_instances
        *  service_licence_period
        *  service_licence_expiration_date
		
## SLA Template Example - A Premium SLA Template

```json
{
  "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/sla-template-descriptor/sla-template-schema.yml",
  "name": "silver-template-example",
  "vendor": "UPRC",
  "version": "2.0",
  "author": "Evgenia Kapassa, Marios Touloupou",
  "description": "This is a silver SLA Template for Haproxy service",
  "sla_template": {
    "template_name": "Silver",
    "offer_date": "2018-11-14T11:35:10Z",
    "expiration_date": "2019-11-14T11:35:10Z",
    "provider_name": "Telefonica",
    "template_initiator": "Evgenia Kapassa",
    "service": {
      "ns_uuid": "0e69ccfd-d9ba-4439-99b8-cd4f2a059457",
      "ns_name": "ns-squid-haproxy",
      "ns_vendor": "eu.5gtango",
      "ns_version": "0.2",
      "guaranteeTerms": [
        {
          "guaranteeID": "g1",
          "guarantee_name": "Availability",
          "guarantee_threshold": "98",
          "guarantee_operator": "greater",
          "guarantee_unit": "%",
          "guarantee_period": "Daily",
          "guarantee_definition": "",
          "guarantee_service_level": "1728sec/24h",
          "target_slo": [
            {
              "target_kpi": "Downtime",
              "target_value": "1728s",
              "target_operator": "less",
              "target_duration": "10s",
              "target_period": "24h",
              "target_service_level":"Downtime less 1728s"
            }
          ]
        }
      ]
    },
    "licences": {
        "service_based": {
			"service_licence_type": "Trial",
			"service_licence_instances": "20",
			"service_licence_period": "30",
			"service_licence_expiration_date": "2018-12-14T11:35:10Z"
		}
    }
  }
}
```
		
		


	



