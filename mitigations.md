# Disable Intospection in production
- Exp: Introspection enabled in prod
- impact: Unwanted exposure of API schema details,enabling potentiaal attacks to design more 
effective attacks
- Risk: Critical
- Check: Run this curl command, check if you get schema in response, disable it.

- security check:
curl -X POST \ -H "Content-Type: application/json" \ -d '{"query":"{__schema{queryType{ name }}"}"}' \ https://myendpoint.com/grphql

- insecure code:
const server = new Apolloserver({
    typeDefs,
    resolvers,
    interospection: true,
});



# Limit Query Depth
- Exp: Potential query depth limitation issue in the codee example here.
 name
     veterinary {
         id
            name
            dogs {
                 id
                name
                    veterinary {
                      id
                      name
                      dogs {
                        id
                        name
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}

- Impact: Can lead to performancee degradation denial of service attacks,resource exhaustion,increased opperational costs.

- Security cheeck
validationRules: [depthLimit(5)] // use this on code


# Use Persisted Queries

- Whitelisting your queries

# Input Validation
- Example: GRAPHQL, API without input validation
- Impaact: Can Lead to injection attacks, XSS,SQL
- RISK: Criticl
- Check: Proper input validaation of all params

insecure code:

mutation{
    updateUserEmail(id:"123",newEmail:"helli@gmail.com"){
        id
        email
    }
}

- Security Check:

const isValidEmaail = (email) => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test{email};

}

# Secuure Direct Objeect References

- Example: GraphQL, API query example here could allow a user to access posts that they don't have permission to view.
- impact: Exposes sensitive data to unauthorized users
- Risk: Critical
- Check: Implement authorizatio checks in a resolver fuction to secure direct object references in graphQL.


Insecure Code:
query{
    user(id:"123"){
        name
        address
    }
}

# Error Handling
- Exp: Verbose error messaging in the example here
- Impact: Exposes sensitive data
- Risk: Critical
- Check: Create a function to parsee and handle GraphQL errors in your application

insecure Code:
{
    "errors":[
        {
            "message":"Cannot query field 'emaill' on type 'user'. Did you mean 'émail'?",
            "locations":[{"line":2,"column":"3}],
            "extensions":{
                "code":"GRAAPPHQL_VALIDATION_FAILED"
            }
        }
    ]
}

# Query Complexity analysis
- Example: Here is an example of bad code that lacks query complexity analysis
- Dos Attacks
- Risk: Critical
- Check: Implement query complexity analysis middleware

- Insecure Code
const typeDefs = gql'
type Book{
    title: String!
    author: String!
    pageCount: Int!
}

type Query{
    books:[Book]
}
;

- Security Check

const server = new ApolloServer{
    typeDefs,
    resolvers,
    ValidationRules[
        createComplexityLimit(1000), // Set Complexity to 1000
    ],
};

# Mass Assignment Check
- Using isAdmin:True to get admin Privilege
- 

# Excessive Data Exposure
- Here is an example of bad code that allowws data exposure of gmaail_token_id.
- Impact: Can Lead to account takeover.
- Risk: Critical
- Check: Implement aa field-level authorization check in the receiver

- insecure code
{
    posts{
        id
        title
        content
        author{
            id
            gmail_token
        }
    }
}


# CVE's available for the Attacks
- CVE-2021-41248
- CVE-2023-38503
- CVE-2023-34047