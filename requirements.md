# Metrics Requirements
## Overview
Metrics system provides a rest point to receive operating system metrics and passes the events through Aiven Kafka instance to Aiven PostgreSQL database.

## Non Functional Requirements 
These are not defined and they will be provided later.
### Security
coming soon

### Performance
coming soon.

### Scalability
coming soon.

## Functional Requirements
### Rest end point
The system will provide a rest point "/metrics". Using rest POST command customers can submit different operating system metrics. Every metric should have a machine number at least. other metric values (cpu and memory) are allowed to be not existing or null. 
When the metrics rest point receives a post command, it will write the received metric to a Kafka topic.

#### Kafka topic problem
Even though it is not expected that Kafka topics will be not available, or down, but if that happen or any other issue happen with Kafka topic making it not unable to response, then a retry topic will be used as an alternative to the main topic. 
