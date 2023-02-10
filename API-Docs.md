# API documentations
Cursif is built completely with [GraphQL](https://graphql.org/). Thus, all request are made by graphql queries and mutation requests.

```
Production:
No endpoint yet

Development:
http://localhost:4000/api
```

> Note: In development, all requests can be done via GraphiQL at [http://localhost:4000/graphiql](http://localhost:4000/graphiql)

## User and Authentication
### Querying users

**Attributes available**
| attribute |
|-----------|
| id        |
| username  |
   
Ex. 
```graphql
query {
  users {
    id
    username
  }
}
```

_You can also query a single user_
query {
  users {
    id
    username
  }
}

### Registration
The registration require 3 attribute. A `username`, `email` and `password`. You can also
include your `first_name` and `last_name`.

**Requirements:**
- The `username` must unique.
- The `email` must be unique
- The password must respect the format.
  - At least 8 characters
  - At least one lower case character
  - At least one upper case character
  - At least one digit or ponctuation character

**Attribute available**
| attribute |
|-----------|
| id        |
| username  |

Ex.
```graphql
mutation {
  register(username: "ghopper", email: "grace.hopper@email.com", password: "GraceHopper!") {
     id
  }
}
```

### Authentication
**Attribute available**
|  attribute  |
|-------------|
| token       |
| user        |

|  attribute (user)  |
|--------------------|
| id                 |
| username           |
| email              |
| first_name         |
| last_name          |


Ex. 
```graphql
mutation {
  login(email: "grace.hopper@email.com", password: "GraceHopper!") {
    token
  }
}
```

#### Query myself

**Attribute available**
|  attribute  |
|-------------|
| id          |
| username    |
| email       |
| first_name  |
| last_name   |

Ex.
```graphql
query {
  me {
    id
    username
    email
    first_name
    last_name
  }
}
```

# Work in progress