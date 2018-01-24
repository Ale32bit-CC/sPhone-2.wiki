# Response object  
This object is returned with every response.  
It always contains a field `status` which can either be  
* *ok* - The request was successful, `data` will contain object returned by action
* *error* - The request failed, `error` will contain an appropriate [Error](object_error) object.