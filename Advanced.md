### Alternate Printers

#### `--tap`

Diplomat supports tap output, by passing the `tap` flag:

```
$ bin/diplomat --tap examples/simple/pass.txt --address https://httpbin.org
TAP version 13
ok 0 GET /status/200 -> 200
```

#### `--debug`

The `debug` flag provides additional information about the differences between the specification's request and response. This flag should not be used in production.

```
$ bin/diplomat --debug examples/simple/pass.txt --address https://httpbin.org
GET /status/200 -> 200
{*http.Response}.Headers["Access-Control-Allow-Credentials"]:
        -: <non-existent>
        +: "true"
{*http.Response}.Headers["Access-Control-Allow-Origin"]:
        -: <non-existent>
        +: "*"
{*http.Response}.Headers["Connection"]:
        -: <non-existent>
        +: "keep-alive"
{*http.Response}.Headers["Content-Type"]:
        -: <non-existent>
        +: "text/html; charset=utf-8"
{*http.Response}.Headers["Date"]:
        -: <non-existent>
        +: "Mon, 18 Mar 2019 14:04:02 GMT"
{*http.Response}.Headers["Server"]:
        -: <non-existent>
        +: "nginx"
{*http.Response}.Body:
        -: []uint8(nil)
        +: []uint8{}
```

### Using Diplomat Validators

Diplomat provides alternate _validators_ that can be embedded in your specification using the syntax `{? validator ?}`. These validators can be used to write more generalized specifications.

#### json_schema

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

### Using Custom Lua Scripts

Diplomat specifications also support the loading of custom [Lua](https://www.lua.org/) scripts, which can be used to add dynamic or calculated values to a specification.

This example shows a specification that's using an `apikey` method instead of providing a hard-coded value. In Diplomat, a _non-validator_ custom Lua script should use the syntax `{{func}}` or `{{ func }}`.

*Note:* Since Diplomat uses spaces to parse first request line (`METHOD /path VERSION`), be cautious when embedding Lua there. In the example below, the first interpolated call to `apikey` _cannot_ contain spaces. Everywhere else, the spaces are optional.

`examples/lua-script/spec.txt`:
```
> GET /response-headers?Apikey={{apikey()}} HTTP/1.1
>
< HTTP/1.1 200 OK
< Apikey: {{ apikey() }}
<
```

In order for this to work, we need to write a Lua script that defines the `apikey` function. To keep the example simple, we'll just return the value we want.

`examples/lua-script/script.lua`
```lua
function apikey()
  return 12345
end
```

Finally, we need to pass our Lua script to Diplomat when running the tests, which can be accomplished with the `--script` CLI argument.

```sh
bin/diplomat examples/lua-script/spec.txt --address https://httpbin.org \
  --script examples/lua-script/script.lua
```

For more information on Lua, check out [the docs](https://www.lua.org/docs.html).