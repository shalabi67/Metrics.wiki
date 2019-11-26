# Metrics Solution Architecture
## Overview
This document provide a solution architecture to the system define in [Requirements](https://github.com/shalabi67/Metrics/wiki/requirements)

## Assumptions
### Data lose is acceptable
since that data will be in a range of 500ms per machine and that data is not critical for the solution, it is acceptable if some records got lost.

### High traffic system
since this will be related to machine metrics, it is expected that this system will have high traffic.

### Consuming order
Even though system is not required to process records in the order as it receive them, but it is important to maintain a way to store them in order.

## Architecture
The solution will consist of the following systems: metrics system, metrics consumer system, and metrics retry system.

### Challenges
#### Scalability
Even requirements did not mention any thing about that, but this is an important topic to discuss. I will not talk about the scalability of postgres or Kafka, but I will concentrate about the solution scalabiliy. Since the system is divide to three independent subsystems, every one of them can scale by it itself. The consumer system can scale by the number of Kafka partitions related to their topic. on the other hand these consumers are asynchronous on nature and they are not like any other single threaded consumers, which mean they can handle multiple message processing.

#### Data loss
Kafka consumers have the possible of suffering from data loss on high traffic system. This is due to have full buffers due to slow message processing. Because consumers processing is fast due to there async implementation this case will be limited. 
On the other hand, if any of the consumer failed while processing some messages these messages are expected to be lost.

### Solution Components
#### Metrics System
This system will provide a rest point where it receive metrics then produce them to a metrics Kafka topic or metrics retry topic if the metrics Kafka topic is down or not responding.
![Metrics System](https://user-images.githubusercontent.com/16915245/69658133-e9567280-107b-11ea-81b3-f97a6a941343.png)

![Metrics System class diagram](https://user-images.githubusercontent.com/16915245/69661778-499ce280-1083-11ea-9174-b7894720524d.png)

![Metrics System Sequence Diagram](https://user-images.githubusercontent.com/16915245/69661836-6802de00-1083-11ea-85b6-dda315965f47.png)




#### Metrics Consumer System
This system will consume messages from metrics topic and write them to postgres database.
![Metrics Consumer System](https://user-images.githubusercontent.com/16915245/69658529-a648cf00-107c-11ea-8a32-fc0a850d86c5.png)


![Metrics Consumer class diagram](https://user-images.githubusercontent.com/16915245/69662382-90d7a300-1084-11ea-93d7-c6a94ec000a8.png)

![Metrics Consumer System Sequence Diagram](https://user-images.githubusercontent.com/16915245/69662430-a51ba000-1084-11ea-837b-e8236293ac84.png)

#### Metrics Retry System
This system will consume messages from metrics retry topic and write them to postgress database.
![Metrics Retry System](https://user-images.githubusercontent.com/16915245/69658881-5ddde100-107d-11ea-90ba-b1f0c3b04571.png)


