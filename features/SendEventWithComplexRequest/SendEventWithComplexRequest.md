# Send event with complex request

```javaScript

const request = {};

if(eventContext.httpRequest.body.sex === 'M') {
 request.sexo = 1;
} else if (eventContext.httpRequest.body.sex === 'F') {
 request.sexo = 2
}

return request;
```