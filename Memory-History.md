The Memory History extension for the EE Debug Toolbar (EEDT) tracks various performance statistics across multiple pages and provides a graph to show the variances. 

### Overview
Memory History is *not* a traditional panel extension. Instead of adding a panel Memory History adds a positionable graph of the various performance points of your ExpressionEngine site over time. There is a dedicated graph for both the Control Panel (for add-on devs) and the "front site". 

> Keep in mind that the data is locked to your ExpressionEngine session ID so logging in/out will reset the tracking statistics. 

The tracking data is cached in the database for 4 hours. 

### Tracked Performance Points
1. Memory Usage 
2. Query Count
3. Execution Time