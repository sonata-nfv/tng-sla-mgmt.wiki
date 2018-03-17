The SLA Manager's internal architecture is shown below.

![SLA Manager Internal Architecture](images/sla_internal_architecture.jpg)

 The **SLA Template Management** component is responsible for receiving all the appropriate information from different stakeholders and formulate a Service Level Agreement in an efficient way. In addition, it is responsible for the mapping of high-level requirements to low-level resource attributes, through a Mapping Mechanism.      
   *  *SLA Template Generator:* ﬁrstly, creates SLA templates for the Provider, and secondly creates the ﬁnal SLA itself. 
   *  *SLA Mapping Mechanism:* mapping between the high-level requirements described by the end-user and the low-level requirements described by the provider, providing efficient and automated one-shot negotiation process.
   *  *SLA Parameter Analyzer:* It is responsible to decide whether the process of the mapping mechanism should be done or not. It should be noted that the mapping results are due to be stored into a repository.


The **SLA Information Management** component takes place during the NS run-time, and is responsible for obtaining historical monitoring data, analyze them and make any adaption if necessary to the SLA mapping results.     
   * SLA Monitor Analyzer: Compare the QoS parameters from the Mapping Repository, with the computed monitoring measurements and check if there is any violation in order to achieve optimization.   

The **SLA Mapping Repository** is responsible for keeping all the produced mapping results from the Mapping Mechanism component. More speciﬁc, it will store the correlations between the high-level and the low-level requirements.

