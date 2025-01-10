****# Introduction to Mule 4: Error Handlers

In Mule 4, error handling is no longer limited to a Java exception handling process that requires you to check the source code or force an error in order to understand what happened. Though Java "Throwable" errors and exceptions are still available

Mule 4 introduces a formal Error concept that’s easier to use. Now, each component declares the type of errors it can throw, so you can identify potential errors at design time.

## Mule Errors

Execution failures are represented with Mule errors that have the following components:

    A description of the problem.

    A **type** that is used to characterize the problem.

    A '**cause**', the underlying Java Throwable that resulted in the failure.

    An "_optional_" '**Error Message**', which is used to include a proper 'Mule Message regarding the problem'.

For example, when an HTTP request fails with a 401 status code, a Mule error provides the following information:

**Description**: HTTP GET on resource ‘http://localhost:36682/testPath’ failed: unauthorized (401)
**Type**: HTTP:UNAUTHORIZED
**Cause**: a ResponseValidatorTypedException instance
**Error Message**:  { "message" : "Could not authorize the user." }

## Error Types:

In the example above, the error type is HTTP:UNAUTHORIZED, not simply UNAUTHORIZED. 
Error types consist of both a "namespace" and "an identifier", allowing you to distinguish the types according to their domain 
For example, HTTP:NOT_FOUND and FILE:NOT_FOUND. 
While connectors define their own namespace, 
Core runtime errors have an implicit one: MULE:EXPRESSION and EXPRESSION are interpreted as one.

Another important characteristic of error types is that they might have a parent type. 
For example, 
HTTP:UNAUTHORIZED has MULE:CLIENT_SECURITY as the parent, 
which, in turn, has MULE:SECURITY as the parent. 
This establishes error types as specifications of more global ones: an HTTP unauthorized error is a kind of client security error, which is a type of a more broad security issue.

These hierarchies mean routing can be more general, since, for example, a handler for MULE:SECURITY catches HTTP unauthorized errors as well as OAuth errors. Below you can see what the core runtime hierarchy looks like:


![](https://docs.mulesoft.com/mule-runtime/latest/_images/error-hierarchy.png)

All errors are either general or CRITICAL, the latter being so severe that they cannot be handled. At the top of the general hierarchy is ANY, which allows matching all types under it.

It’s important to note the UNKNOWN type, which is used when no clear reason for the failure is found. This error can only be handled through the ANY type to allow specifying the unclear errors in the future, without changing the existing app’s behavior.

When it comes to connectors, each connector defines its error type hierarchy considering the core runtime one, though CONNECTIVITY and RETRY_EXHAUSTED types are always present because they are common to all connectors.

## Error Handlers