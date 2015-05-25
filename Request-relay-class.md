For an incoming request, make a further request to a different host but with otherwise the same request 'values', ie.
* method
* path
* body
* headers
* query string
* scheme

The code for this exists somewhere, it could be used to make requests to new services from legacy applications whilst providing access control in the legacy application.

Allow for overriding some parts of the original request, the default behaviour is to simply change the host.