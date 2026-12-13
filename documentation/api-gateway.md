1. What Does an API Gateway Do?
An API Gateway acts as a single entry point between client
applications and backend services. Instead of communicating directly
with multiple services, clients send requests to the gateway.

The gateway receives each request, identifies the required service, and
forwards the request to that service. It can also handle common tasks
such as authentication, rate limiting, request validation, and logging.
Main responsibilities
1. Single entry point: Provides one endpoint through which clients
   access backend services.
2. Request routing: Directs incoming requests to the appropriate
   microservice.
3. Authentication: Can verify a client's identity or validate
   access tokens before forwarding requests.
4. Rate limiting: Controls the number of requests a client can make
   within a given period to help prevent abuse and overload.
5. Logging and monitoring: Records request details and helps
   monitor API activity.
Example: Place Order Request
In a food ordering application, when a customer clicks Place Order,
the request is sent to the API Gateway. The gateway routes it to the
Order Service, which processes the order. The Order Service may then
communicate with other services, such as the Payment Service and
Restaurant Service, as required.
Customer Application
        |
        | Place Order request
        v
   API Gateway
        |
        | Routes request
        v
    Order Service
        |
        v
  Order Processing
The API Gateway simplifies client communication because the customer
application does not need to know the internal addresses of individual
backend services.
2. Five Microservices Best Practices
1. Single Responsibility
Each microservice should focus on one specific business capability. For
example, the Payment Service should handle payment-related operations,
while the Order Service should manage orders.

This makes services easier to understand, develop, and maintain.
2. Loose Coupling
Microservices should have minimal dependencies on one another. They
should communicate through clearly defined APIs or messaging mechanisms
rather than relying on another service's internal implementation.

This allows one service to change without unnecessarily affecting other
services.
3. Independent Deployment
Each microservice should be deployable separately without requiring the
entire application to be redeployed.

For example, an update to the Notification Service should not require
redeploying the Order Service or Payment Service.
4. Fault Isolation
A failure in one microservice should not cause the entire application to
fail.

For example, if the Notification Service becomes unavailable, customers
should still be able to place orders and make payments. Techniques such
as timeouts, retries, and circuit breakers can help improve fault
isolation.
5. Independent Scaling
Each microservice should be scalable according to its own workload.

For example, if the Order Service receives a large number of requests
during a promotion, additional instances of that service can be deployed
without scaling every other service.
3. Summary
An API Gateway provides a common entry point for clients and routes
requests to the appropriate backend services. It can also provide shared
capabilities such as authentication, rate limiting, and request
monitoring.

The five important microservices best practices are:
1. Single responsibility
2. Loose coupling
3. Independent deployment
4. Fault isolation
5. Independent scaling
Following these practices helps make a microservices-based application
modular, maintainable, resilient, and scalable.
