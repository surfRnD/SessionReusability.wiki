# Session reusability

* What is the topic about?
   When invoking a REST call or a SOAP request in the form of inbound/outbound, the header "Authorization" always creates a new session on SNOW instance. It slowly adds up the performance issues and degrades the login action time because each new session record is an expensive operation. This idea is about solving that problem.

* How is it useful?
   Overall SNOW performance improves w.r.t integration request/response cycle.

* How to implement the solution?
   