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

### Metrics System
This system will provide a rest point where it receive metrics then produce them to a Kafka topic