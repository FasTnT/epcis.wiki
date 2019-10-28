# Architecture

The project architecture is kept as simple as possible in order to have a codebase comprehensive and maintainable.

The architecture can be simplified to the following schema:
![Architecture](https://github.com/FasTnT/epcis/blob/develop/documents/Architecture_schema.png)

All the endpoints (capture and query) are located in the same API, under different endpoints. The endpoints are different depending on the content-type sent in the request, but the logic to perform the capture and queries is the same, independent of the content-type of the request.

## Project dependencies

The solution's projects are organized as follows:
![Depndencies](https://github.com/FasTnT/epcis/blob/develop/documents/Dependency_graph.png)

As the domain project is not referencing any final implementation of EPCIS formatting or storage, it is easy to add new formats or new database support to the solution.