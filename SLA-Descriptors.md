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
	*  offered_date
	*  valid_until
*  ns - contains detailed information for the linked Network Service
    *  ns_uuid
	*  ns_vendor
	*  ns_name
	*  ns_version
	*  ns_description
*  guaranteeTerms - contains detailed information for the sla guarantee terms
    *  guaranteeID
	*  name
	*  definition
	*  value
	*  operator
	*  unit
	*  serviceLevelObjetive  - details for the specific slo
	    *  duration
		*  parameters
		*  serviceLevel
		*  target_value
		*  serviceLevelDetail - details foreach component of the slo
		
## SLA Template Example - A Premium SLA Template

``

{

  "descriptor_schema": "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/sla-template-descriptor/sla-template-schema.yml",

  "name": "example-sla-template-premium",

  "vendor": "tango-sla-template",

  "version": "1.0",

  "author": "Evgenia Kapassa, Marios Touloupou",

  "description": "This is a simple SLA Template for 5GTANGO Release 1",

  "sla_template": {

    "template_name": "Premium",

    "offered_date": "2018-05-30 10:00:00",

    "valid_until": "2019-05-30 10:00:00",

    "ns": {

      "ns_uuid": "413635ba-490a-46e0-a022-fc6f7186c26c",

      "ns_vendor": "eu.sonata-nfv.service-descriptor",

      "ns_name": "sonata-demo",

      "ns_version": "0.2.1",

      "ns_description": "The network service descriptor for the SONATA demo, comprising iperf, a firewall, and tcpump.",

      "guaranteeTerms": [

        {

          "guaranteeID": "g1",

          "name": "Resilience ",

          "definition": "Resilience is the persistence of dependability when facing changes",

          "value": "60000",

          "operator": "greater",

          "unit": "sec",

          "serviceLevelObjetive": {

            "period": "Daily",

            "parameter": "Resilience",

            "serviceLevel": "1min/24h",

            "duration": "86400",

            "target_value": "60000",

            "serviceLevelDetail": [

              {

                "unit": "ms",

                "value": "6000",

                "operator": "greater"

              },

              {

                "unit": "86400",

                "value": "sec",

                "operator": "equal"

              }

            ]

          }

        }

      ]

    }

  }

}

``
		
		


	



