In this example, we are specifying the validator `json_schema`, which is provided by Diplomat. `json_schema` accepts a [JSON Schema specification](https://json-schema.org/specification.html), and will compare the response body output to that specification instead of looking for an exact match

Note: In this example we're also using the Diplomat helper `file` to load that schema from a file.

`examples/json-schema/spec.txt`:
```
> POST /post HTTP/1.1
> Accept: text/plain
> Content-Type: application/json
The request body
< HTTP/1.1 200 OK
{? json_schema(file("examples/json-schema/post-schema.json")) ?}
```

```
$ bin/diplomat examples/json-schema/spec.txt --address https://httpbin.org
✓ POST /post -> 200
```

The schema given in `examples/json-schema/post-schema.json`:
- only validates two top-level properties: `data` and `headers` (`additionalProperties` as true tells it to ignore any extras)
- checks that the `data` property is a string that matches a given value _exactly_
- checks that the `headers` property contains exactly five properties, listed in `required`
- checks that the `Accept`, `Content-Length`, and `Content-Type` headers match given values _exactly_
- checks that the `Host` and `User-Agent` headers exist with the correct type of "string", but doesn't care about their values

```json
{
  "type": "object",
  "additionalProperties": true,
  "required": [
    "data",
    "headers"
  ],
  "properties": {
    "data": {
      "type": "string",
      "const": "The request body\n"
    },
    "headers": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "Accept",
        "Content-Length",
        "Content-Type",
        "Host",
        "User-Agent"
      ],
      "properties": {
        "Accept": {
          "type": "string",
          "const": "text/plain"
        },
        "Content-Length": {
          "type": "string",
          "const": "17"
        },
        "Content-Type": {
          "type": "string",
          "const": "application/json"
        },
        "Host": {
          "type": "string"
        },
        "User-Agent": {
          "type": "string"
        }
      }
    }
  }
}
```

Feel free to experiement with the JSON schema in this example. Check out the [JSON Schema specification](https://json-schema.org/specification.html) to learn more about the schema syntax.