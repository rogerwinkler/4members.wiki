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


# The Backend / The Server

## Database Server
We decided on using a relational database in the back since a membership management solution like 4members is a data-centric application.

PostgreSQL is used as persistent storage in the back. PostgreSQL is a widely used relational database in the open source software arena. It’s been around for quite some time and hence is very solid, stable and reliable. PostgreSQL has been ported to most every unix dialect. It runs on Linux which is important to deploy the server from a (hopefully) free-of-charge cloud application platform, like for instance Heroku.

##	Web Server
Express on top of Node is used to serve HTTP-Requests coming over the network (Internet). The served routes include the version of the API (for example “.../api/v1.12/...”) to allow to run different versions of the API concurrently and thus allow clients/users to transition between releases smoothly.

## Security
4members makes use of CORS (Cross-Origin Resource Sharing) that uses additional HTTP headers to let a user agent gain permission to access selected resources from a server on a different origin (domain) than the site currently in use. A user agent makes a cross-origin HTTP request when it requests a resource from a different domain, protocol, or port than the one from which the current document originated.

Passwords are hashed and compared by use of the well known and largely accepted bcrypt library.

Third-party authentication, for instance through a Facebook or Twitter account,  is based on Passport and jwt.


# The Frontend / The Client

## Frontend Development Framework
Web frontend development is based on the Vue.js framework. Vue.js is one of the more modern HTML, CSS and Javascript frameworks. It’s believed to have a less steep learning curve and less complexity. Also, it is less restrictive than Angular and less complex than the React library.

##	Frontend Design
4members is a multi-user/multi-tenant application. In order to grow functionality over time, development is divided into modules. Modules should be clearly divisible in functionality and run pretty independently from each other.

## Design Paradigm
4members is implemented as a Single Page Application (SPA).

Web frontend design has a tendency to change quickly because it is often the only differentiation factor between solutions for the same purpose. In the past, libraries like Twitter Bootstrap have been used largely. Nowadays,  Material is more commonplace. Thus, we have decided to use a Material Design for the layout and look of the web frontend.

Although, 4members by design uses CSS. Hence, style options can simply be changed by changing the according style sheets.
