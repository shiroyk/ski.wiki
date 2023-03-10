The **Model** consists of a **[Source](#source)** and a **[Schema](#schema)**.

# Source
The **source** is the configuration of an extract task.
```yaml
source:
  name: test # name of the model
  http: | # http request 
    https://example.com
    user-agent: cloudcat
  proxy:  # The request proxy URL. "http", "https" and "socks5" are supported.
    - https://example1.com
    - https://example2.com
  timeout: 60s # the extract task timeout
```

The [HTTP Request](https://en.wikipedia.org/wiki/HTTP#HTTP/1.1_request_messages) syntax consist of:<br/> a request line, consisting of the case-sensitive request method, a [space](https://en.wikipedia.org/wiki/Space_(punctuation)), the requested URL, another space, the protocol version, a [carriage return](https://en.wikipedia.org/wiki/Carriage_return), and a [line feed](https://en.wikipedia.org/wiki/Line_feed), e.g.:
```http
GET https://example.com HTTP/1.1
```
When only the requested URL exists, the default request method is **GET** and the protocol version is **HTTP/1.1**.
```
https://example.com
```
zero or more [request header fields](https://en.wikipedia.org/wiki/HTTP_request_header_field) (at least 1 or more headers in case of HTTP/1.1), each consisting of the field name, a colon, optional leading [whitespace](https://en.wikipedia.org/wiki/Whitespace_(computer_science)), the field value, an optional trailing whitespace and ending with a carriage return and a line feed, e.g.:
```http
Host: www.example.com
Accept-Language: en
```
an empty line, consisting of a carriage return and a line feed;<br/>
an optional [message body](https://en.wikipedia.org/wiki/HTTP_message_body).
# Schema
Schema definitions a data structure.
A schema has the following attributes.
 - type
 - format
 - init
 - rule
 - properties
## Type
The **type** keyword defines the type of property.
Keyword must be one of the six primitive types string.
 - string
 - number
 - integer
 - boolean
 - object
 - array
## Format
The **format** keyword defines the format of property.
Keyword value is same as the **[type](#type)** keyword.
The default formatter converts the string to the specified format type.
If format type is object or array, the string will be deserialized using JSON..
## Init
The **init** keyword defines the initial extract rules.
If property **[type](#type)** isn't **object** or **array** can be omitted.
## Rule
The **rule** keyword defines the property's extract rules.
## Properties
The **properties** keyword defines the property's properties.
If property **[type](#type)** isn't **object** or **array** can be omitted.
## Example
### String
This schema defines an object with the **string** type properties.
```yaml
type: string
rule: { gq: foo }
```
The above configuration can be abbreviated. **Only support the property is string type**.
```yaml
{ gq: foo }
```
### Number
This schema defines an object with the **number** type properties.
```yaml
type: number
rule: { gq: foo }
```
### Integer
This schema defines an object with the **integer** type properties.
```yaml
type: integer
rule: { gq: foo }
```
### Boolean
This schema defines an object with the **boolean** type properties.
```yaml
type: boolean
rule: { gq: foo }
```
### Object
This schema defines an object with the **object** type properties.
```yaml
type: object
properties:
  name: { gq: foo }
  star:
    type: integer
    rule: { gq: foo }
```
### Array
This schema defines an object with the **array** type properties.
```yaml
type: array
properties:
  title: { gq: foo }
  price:
    type: number
    rule: { gq: foo }
```
### Example
HackerNews
```yaml
type: array
init:
  - gq: "#hnmain tbody -> slice(2) -> child('tr:not(.spacer,.morespace,:last-child)')"
    js: |
        content?.reduce((acc, v, i, arr) => {
          if (i % 2 === 0) {
            acc.push(arr.slice(i, i + 2).join(''));
          }
          return acc;
        }, [])
properties:
  index:
    type: integer
    rule:
      - gq: .rank
        regex: /[^\d]/
  title: { gq: .titleline>:first-child }
  by: { gq: .hnuser }
  age: { gq: .age }
  comments:
    type: integer
    rule:
      - gq: .subline>:last-child
        regex: /[^\d]/
```