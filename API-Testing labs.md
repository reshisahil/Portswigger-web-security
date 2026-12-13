# Lab 1: Exploiting an API Endpoint Using Documentation
## Objective

Understand how API documentation can help security testers discover available endpoints and identify potentially vulnerable functionality.
Concepts Learned

    API endpoint discovery

    API documentation

    HTTP methods

    Attack surface identification

    API security testing

# Methodology

    Explored the application's available API documentation.

    Examined the documented API endpoints and their supported operations.

    Identified an endpoint that exposed functionality not readily accessible through the normal application interface.

    Analysed the endpoint and its behaviour using HTTP requests.

    Used the discovered functionality to complete the lab.

# Key Learning

API documentation can expose information about an application's available endpoints, supported HTTP methods and functionality.

This information can help security testers identify additional attack surfaces that might not be visible through normal frontend interactions.

An endpoint being documented or accessible does not mean that users are authorized to perform every operation it supports. Proper authentication and authorization checks must be enforced server-side.
Security Recommendations

    Avoid exposing sensitive API documentation unnecessarily.

    Enforce authentication and authorization on every endpoint.

    Restrict HTTP methods to those required by the application.

    Regularly review API documentation and exposed functionality.

## Lab 2: Finding and Exploiting an Unused API Endpoint
Objective

Understand how unused or deprecated API endpoints can introduce security risks and increase an application's attack surface.
Concepts Learned

    API endpoint enumeration

    Unused and deprecated endpoints

    API versioning

    Attack surface discovery

    Backend security testing

# Methodology

    Investigated the application's API functionality.

    Examined available endpoints and identified functionality that was not actively used by the frontend.

    Investigated the unused endpoint and analysed its behaviour.

    Tested the endpoint through HTTP requests.

    Identified and exploited the exposed functionality to complete the lab.

# Key Learning

An API endpoint does not automatically become inaccessible just because the frontend stops using it.

Applications may retain older, unused or deprecated endpoints that remain accessible to external clients.

These endpoints can introduce security risks, particularly when they have outdated or inconsistent security controls.

Security testers should investigate both actively used and unused API endpoints.
Security Recommendations

    Remove obsolete and unnecessary API endpoints.

    Regularly audit API versions and deprecated functionality.

    Apply consistent authentication and authorization checks.

    Maintain an inventory of exposed API endpoints.

    Include unused endpoints in security assessments.

Overall Takeaways

These two labs helped me understand the importance of API endpoint discovery during security assessments.

The major concepts I learned:

    API documentation can reveal additional application functionality.

    Endpoints that are not exposed through the frontend may still be accessible.

    Unused and deprecated endpoints can increase the attack surface.

    Authentication and authorization must be enforced independently of frontend restrictions.

    API security testing requires examining backend functionality, not just the visible user interface.

## Key Takeaway: Never assume that an API is secure simply because its endpoints are undocumented or unused by the frontend.
