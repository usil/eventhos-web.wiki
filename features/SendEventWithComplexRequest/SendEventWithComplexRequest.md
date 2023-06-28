# Send event with complex request

### Example

```javaScript

const request = {};

if(eventContext.httpRequest.body.sex === 'M') {
 request.sexo = 1;
} else if (eventContext.httpRequest.body.sex === 'F') {
 request.sexo = 2
}

return request;
```

***Nota: Remember that you cannot use vanilla javascript libraries or external things like fs, import, require, etc.***

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Diego Ramos  | 28 Jun 2023  |