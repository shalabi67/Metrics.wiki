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
The system will provide a rest point "/metrics". Using this rest POST command customers can submit different operating system metrics. Every metric should have a machine number at least. other metric values (cpu and memory) are allowed to be not existing or null. 
When the metrics rest point receives a post command, it will write the received metric to a Kafka topic called **Metrics**.

#### Kafka topic problem
Even though it is not expected that Kafka topics will not be available, or down, but if that happen or any other issue happen with Kafka topic making it unable to response, then a retry topic will be used as an alternative to the main topic. 

### Consume to database
Kafka consumer will consume metrics from Kafka Metrics topic and write these metrics to postgres database.

#### Postgres database not responding
if for any reason while writing to postgres database the write operation fail, then consumer system will write the consumed metric to a retry Kafka topic called **MetricsRetry**.

### Consume from Kafka MetricsRetry topic
Consumer system will consume messages from Kafka MetricsRetry topic and write them to postgres database.
