Cursif is built with [GraphQL](https://graphql.org/), a query language for APIs. You can use it to request the exact data you need, and therefore limit the number of requests you need.

Code Society's endpoint: `https://api.codesociety.xyz/api`

## Getting Start
If you are new with GraphQL, we recommend that you read [GraphQL's Introduction](https://graphql.org/learn/). 

Cursif GrapQL endpoint is at `/api`. You can use the official Code Society Instance `https://api.codesociety.xyz/api`.

# Run GraphQL Queries and Mutation
## Interactive explorer 
You can explore the API using an interactive GraphQL explorer, such as: 
- [Postman](https://postman.com)
- [`On Code Society's Cursif`](https://api.codesociety.xyz/graphiql)
- [`On your own instance`](http://localhost:4000/graphiql)

## Authentication (example)
Authentication requires `email` and `password`.
 
```graphql
mutation {
  login(email: "grace.hopper@email.com", password: "GraceHopper123!") {
    token
    user {
      id
      username
      email
      firstName
      lastName
  }
}
```

## Registration (example)
Registration require **3** parameters, `username`, `email` and `password`. You can optionally
include your `firstName` and `lastName`.

```graphql
mutation {
  register(
    username: "ghopper",
    firstName: "Grace",
    lastName: "Hopper",
    email: "grace.hopper@example.com", 
    password: "GraceHopper!"
  ) {
    username
    firstName
    lastName
    email
    password
  }
}
```

# References