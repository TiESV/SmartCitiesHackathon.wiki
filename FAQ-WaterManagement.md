**FAQ on Water Management**

**Q1. We initialized the project. The start and stop execution work. There are some queries that work (resident count=1200) but a few queries fail because the attributes don't exist (for example, contaminated standpipes). How do we simulate for a period of time so that the attributes get populated?**

A1. You can start and stop the simulation using StartExecution and StopExecution Queries.

Currently Standpipes does not have directly query-able contaminated status. You will be notified of the contaminated status of standpipes over websocket if you have instrumented the pipes. 