Introduction to Mule 4: Error Handlers

In Mule 4, error handling is no longer limited to a Java exception handling process that requires you to check the source code or force an error in order to understand what happened. Though Java "Throwable" errors and exceptions are still available

Mule 4 introduces a formal Error concept that’s easier to use. Now, each component declares the type of errors it can throw, so you can identify potential errors at design time.

Mule Errors

Execution failures are represented with Mule errors that have the following components:

    A description of the problem.

    A 'type' that is used to characterize the problem.

    A 'cause', the underlying Java Throwable that resulted in the failure.

    An "optional" 'Error Message', which is used to include a proper 'Mule Message regarding the problem'.

For example, when an HTTP request fails with a 401 status code, a Mule error provides the following information:

Description: HTTP GET on resource ‘http://localhost:36682/testPath’ failed: unauthorized (401)
Type: HTTP:UNAUTHORIZED
Cause: a ResponseValidatorTypedException instance
Error Message:  { "message" : "Could not authorize the user." }

Error Types:

In the example above, the error type is HTTP:UNAUTHORIZED, not simply UNAUTHORIZED. 
Error types consist of both a "namespace" and "an identifier", allowing you to distinguish the types according to their domain 
For example, HTTP:NOT_FOUND and FILE:NOT_FOUND. 
While connectors define their own namespace, 
Core runtime errors have an implicit one: MULE:EXPRESSION and EXPRESSION are interpreted as one.


![image](https://github.com/user-attachments/assets/c1bb6b5b-cb62-4aba-97a9-fa2605e0a10e)

![](https://docs.mulesoft.com/mule-runtime/latest/_images/error-hierarchy.png)