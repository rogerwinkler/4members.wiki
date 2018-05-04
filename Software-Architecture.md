## Introduction
4members is an open source project implementing a membership management for clubs and associations. It is designed to be served from the cloud.

This page provides information about the server-side and client-side software stacks used and the various concepts, like for instance authentication or seccurity in general.


## Philosophy
Since 4members is an open source project and the software runs under an MIT license building bricks from bottom to top rely on open source software, tools, services, methodologies and techniques. We try to use open source standards as much as possible to the benefit of the open souce community and its members.



## Overview
The overall architecture of 4members follows a client-server approach and is microservices based. The backend provides services through a well defined RESTful API. Versioning is applied to the API in order to be able to serve multiple releases of the API concurrently and thus decoupling upgrade times of productive environments from development. The web frontend (client) is based on HTML, CSS and Javascript (JS) glued through the Vue.js famework.

The decision to use Node (and NPM) on the server was well thought over and chosen in order to be able to use Javascript on the server side as well as on the client side in order to make life a little bit easier for developers working on both ends. 

That's also the reason we decided on implementing the data access methods completely im Javascript on Node and 
forget about stored procedures in the underlying PostgreSQL database. This may not be as well performing, but
it would make our lives easier, if we had to switch the database backend to a different flavour.

Thus besides SQL and the database DDL no additional programming language skills besides Javascript are required.


