### General architecture
This is a classic REST api architecture. <br/>
We use C++ for the backend and the frontend is written in Angular2.<br/>
API endpoints are handled by the MainRequestHandler which redirects to the appropriate module Handler.<br/>
Each module is independant from other modules and can have or not its own database.

<img src="https://github.com/celian-garcia/firefly/blob/master/docs/images/MainArchitecture.png"/>

### Sequence Diagram
<img src="https://github.com/celian-garcia/firefly/blob/master/docs/images/firefly_worker.png" width="130" />