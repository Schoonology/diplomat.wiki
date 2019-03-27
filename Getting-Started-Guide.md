## Installation

```sh
# download the repo code
git clone git@github.com:testdouble/diplomat.git
cd diplomat

# build the binary in bin/diplomat
make

# link the binary to make the tool available globally
make install
```

## Usage

To see the usage information for diplomat, pass the `--help` flag:

```sh
bin/diplomat --help
```

Diplomat accepts one or more files or globs, and a required `--address` argument containing the host URL.

```sh
bin/diplomat examples/simple/pass.txt --address https://httpbin.org
```

## Writing Specifications

In order to define a test in Diplomat, you'll need to provide what we call a _specification_. A specification is a file containing a request and its expected response.

This is an example of a lightweight specification that checks for a status code (`examples/simple/pass.txt`):

```
You can put any amount of text above the specification in a text file.
Like comments, it will be ignored by the parser.

> GET /status/200 HTTP/1.1
>
< HTTP/1.1 200 OK
< Content-Length: 0
<
```

To run this specification as a test using Diplomat:

```
$ bin/diplomat examples/simple/pass.txt --address https://httpbin.org
✓ GET /status/200 -> 200
```

The command doesn't output any diff information, which means the test passed. Let's look at a specification that we know will fail (`examples/simple/fail.txt`):

```
We don't expect this specification to pass, because the status code and text don't match!

> GET /status/200 HTTP/1.1
>
< HTTP/1.1 422 UNPROCESSABLE ENTITY
< Content-Length: 0
<
```

```
$ bin/diplomat examples/simple/fail.txt --address https://httpbin.org
✗ GET /status/200 -> 422
Status:
        - 422 UNPROCESSABLE ENTITY
        + 200 OK
```

Running this specification through Diplomat provides output that `Status` is not expected.

Currently supported file extensions for specifications: `.txt`, `.md`, `.markdown`.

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