# Testing
## Overview
Due to limitation on resources this system just did a unit test, but it is build in such  a way adding integration or system tests will not change exiting unit test. you simply need just to change the systems that used by these tests. 

Looking at the unit tests you find every test is about three parts, initialize system under test, do test action, and validate test results.

Initializing system under test is done through a set of factories which create and initialize needed test systems objects. these test system facade the actual systems. 

Mocking is used to mock Kafka systems and Postgres.

## Design
### Metrics Add Test
![Metrics Add Test](https://user-images.githubusercontent.com/16915245/69666421-83261b80-108c-11ea-9418-19a26e7a6370.png)

![Add Metrics Testing](https://user-images.githubusercontent.com/16915245/69665669-24ac6d80-108b-11ea-94dc-9dfe4ce2e438.png)

### Metrics Consume Test
![MetricsConsumingTest](https://user-images.githubusercontent.com/16915245/69666890-4c9cd080-108d-11ea-93dd-846043a81807.png)

![Consume Metrics Testing](https://user-images.githubusercontent.com/16915245/69666095-f9764e00-108b-11ea-9401-94ec16364560.png)
