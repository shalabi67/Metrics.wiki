# Metrics Solution Architecture
## Overview
This document provide a solution architecture to the system define in [Requirements](https://github.com/shalabi67/Metrics/wiki/requirements)

## Assumptions
### Data lose is acceptable
since that data will be in a range of 500ms per machine and that data is not critical for the solution, it is acceptable if some records got lost.

### high traffic system
since this will be related to machine metrics, it is expected that this system will have high traffic.

### Consuming order
Even though system is not required to process records in the order as it receive them, but it is important to maintain a way to store them in order.

## Architecture
The solution will consist of the following systems: metrics system, metrics consumer system, and metrics retry system.

### Solution Components
#### Metrics System
This system will provide a rest point where it receive metrics then produce them to a metrics Kafka topic or metrics retry topic if the metrics Kafka topic is down or not responding.
![Metrics System](https://user-images.githubusercontent.com/16915245/69658133-e9567280-107b-11ea-81b3-f97a6a941343.png)

#### Metrics Consumer System
This system will consume messages from metrics topic and write them to postgres database.
![Metrics Consumer System](https://user-images.githubusercontent.com/16915245/69658529-a648cf00-107c-11ea-8a32-fc0a850d86c5.png)

#### Metrics Retry System
This system will consume messages from metrics retry topic and write them to postgress database.
![Metrics Retry System](https://user-images.githubusercontent.com/16915245/69658881-5ddde100-107d-11ea-90ba-b1f0c3b04571.png)


