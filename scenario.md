# Scenario 1
- Find all subdomains of *.shopifycloud.com and send a random query to /graphql filterout bad requests
- Use introspection to find out what queries you can run on any endpoint.
- Realise it includes references to beer
- Send crafted queries to find out what is possible to discover
- Realise thaat this should be internal only
- Very simple information disclosure
- X-Forwarded-For: 127.0.0.1

# Scenario 2
- By querieng the Graphql API directly it was possible for a user to haave some information about internal activity on a Hackerone Report.
- By realising thee "latest_activity_id" aand "latest_activity_at" returned some  info informaation on internal comments
- Information disclosure again.

# Scenario 3
- As victim, Creaatee aa saandbox team and create report
- Add attacker as a participant for thee report
- As viictim, create some internal comments(team -only comments)/ assign group for the report.
- As attacker, request to url"/////"

# Scenario 4

To simplify reproducing I provided a simple html PoC file.

    1. Start python static http server in directory with poc file: python3 -m http.server (this step is required to bypass CORS restrictions for opening local file in the browser)
    2. Open file in the browser: http://localhost:8000/ws.html
   3.  GraphQL schema dump will be displayed on the page

The problem occurs because of the websocket request with type start(maybe others too, I didn't check) allows to pass introspection query in it ({type: "start", payload: {query: "query IntrospectionQuery{ ... }"}})


# Scenario 5
- Sometimes caching mecanism can give 403 forbidden. So try making new requests instead of using repeater.
- https://rikeshbaniya.medium.com/authorization-bypass-due-to-cache-misconfiguration-fde8b2332d2d

# Scenario 6
- Change operation name from like loginUser -> LoginAdmin
- OR operation name = User -> Operation name= Admin

- https://oussamarahali.com/blog/butterfly-effect-zero-click-account-takeover/


# Scenario 7

- If some variables like is_authorized: false or authorized: true is passing through the request change it.
- Or try to send the request to intruder and guessing admin usernames for getting admin privelege.

- https://www.praetorian.com/blog/exploiting-broken-authentication-control-graphql/

# Scenario 8
- Access or modify data they shouldn’t.
- Use hidden or internal APIs.
- Change IDs, usernames, file paths, or parameters to access others’ resources.
- Perform actions without proper permissions.
- https://hackerone.com/reports/981472


# Scenario 9
- Check any external links are passing through the request. 
- If yes then try SSRF like using burp collaborator. 
- https://hackerone.com/reports/614355

# Scenario 10
- use X-Response-Time: 200
- https://hackerone.com/reports/885539

# Scenario 11
- Disabled account can still use GraphQL endpoint
- Try accessing or retrieveing information with a account that is disabled
- https://hackerone.com/reports/608656

# Scenario 12
- A deactivated user can access data through GraphQL
    Login as admin
    Create a user
    Deactivate the user
    Create an api token for the deactivated user
    Use the token in GraphQL requests such as (replacing url and token)

- https://hackerone.com/reports/1192460

# Scenario 13




 # Common Misconfigurations if Graphql
 - Introspection Query
    - To test a server for GraphQL introspection misconfiguration:
        1) Intercept the HTTP request being sent to the server
        2) Replace its post content / query with a generic introspection query to fetch the entire backend schema
        3) Visualize the schema to gather juicy API calls.
        4) Craft any potential GraphQL call you might find interesting and HACK away!



# More Reports
- https://hackerone.com/reports/2207248 (Change in invoice number leaking others info)
- https://hackerone.com/reports/1618347 (25k Dollars)
- https://hackerone.com/reports/2122671 (12.5k Dollar)(IDOR in license and certification deletion mecanism).
- https://github.com/reddelexc/hackerone-reports/blob/master/tops_by_bug_type/TOPGRAPHQL.md(List of Reports)