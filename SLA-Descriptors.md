# SLA Templates

## Overview
*Short overview taken from 5GTANGO's [deliverable D4.1.](https://git.cs.upb.de/5gtango/deliverables/wikis/d41/Schema-for-descriptors)*

An SLA template descriptor incorporates metrics such as specific objectives or quality attributes, parameters as well as expressions (i.e., rules) between parameters. The proposed YAML schema, based on ISO/IEC DIS 19086-2, aims to specify the main building blocks of an SLA template and also presents an expression (i.e., function) that allows any service provider to specify any metric included in a template (e.g., availability, response time, etc.).

## Data Model
Following the ISO-19086-2 SLA specification, the main 5GTANGO SLA Templates building block of the data model are the following:
* sla_template: Give general details regarding the SLA Template
* objectives: High Level Service Level Objective (SLO) (e.g. NS availability).
* metrics:  corresponds to how to measure the requirement.
* expression: The expression is a function under which the specific metric of the SLA should obey.
* parameters: The parameter "links" the metric with a set of parameters that need to be accompanied with the metrics (expressing in detail each metric).    

![ SLA Template Data Model](images/sla_data_model.jpg)

Extra standard fields - in order to be consistent with othe 5GTANGO decriptors (i.e. service descriptor, policy descriptor etc.) are the following:

* descriptor_schema: referenced to the corresponding schema of a descriptor (e.g., URL or local path)
* vendor: will identify the template uniquely across all template vendors.
* name: a name for the sla template 
* version: names the version of the template descriptor.
* author: describes the author/s of the sla template descriptor.
* description: provides an arbitrary description of the sla template descriptor.

## SLA Descriptor Schema

The SLAD schema and examples can be found [here](https://github.com/sonata-nfv/tng-schema/tree/master/sla-template-descriptor)


# SLA Agreements
`to-do`