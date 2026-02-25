# Graphw00f
- Used for detecting version of a graphql endpoint.
- From that we can try to find some vulnerabilities if any present with the version.


    - Commands
        - python3 main.py -f -t https://example.com



# Clairvoyance
    - If graphql introspection is disabled we can try this tools for getting graphql schema.

    - commands
       - clairvoyance https://example.com/graphql -o schema.json

# graphql-cop
    - used for DoS checking on a webite
      - python3 graphql-cop.py https://example.com/

# BatchQL
    - Detections
        - This tool is capable of detecting the following:

        - Introspection query support
        - Schema suggestions detection
        - Potential CSRF detection
        - Query name based batching
        - Query JSON list based batching

    - python3 batch.py -e https://example.com
    - python batch.py -e http://re.local:5000/graphiql -p localhost:8080(Enumeration)

# Denial-Of-Services
    - using single query multiple times 
    - If no limitation is configured server will out of memory
    - generating errors for multiple time or using aliases in a single request cause dos.
    query{
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
        user1:user(id:"1"){name}
    }

# Goctopus
- https://escape.tech/blog/introducing-goctopus/


# misconfig-mapper
-  Perform a scan to enumerate all misconfigured third-party services
    - ./misconfig-mapper -target "yourcompanyname" -service "*" -delay 1000

- Perform a detection-only scan to enumerate all third-party services (without checking for any misconfigurations)
    - $ ./misconfig-mapper -target "yourcompanyname" -service "*" -skip-misconfiguration-checks true

- Only test for one specific service (by ID or name)
    - ./misconfig-mapper -target "yourcompanyname" -service 1
    - ./misconfig-mapper -target "yourcompanyname" -service "drupal"

# Simple Query

query{
    __typename
}

# Graphinder 
- A tool for quickly discovering GraphQL endpoints through the use of subdomain enumeration, script analysis, and bruteforce techniques.
- https://github.com/Escape-Technologies/graphinder


# Wordlist for Graphql
 - https://github.com/Escape-Technologies/graphql-wordlist


 # Cheatsheet
- https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
- https://github.com/ivanversluis/pentest-hacktricks/blob/master/pentesting/pentesting-web/graphql.md

# Practice 
- https://crackmes.one/