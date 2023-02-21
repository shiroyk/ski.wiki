The **Model** consists of a **[Source](#source)** and a **[Schema](#schema)**.

## Source
The **source** is the configuration of an extract task.
```yaml
source:
  name: test # name of the model
  url: https://example.com # url of the source
  proxy:  # one or more proxy
    - https://example1.com
    - https://example2.com
  timeout: 60s # the extract task timeout
  header: # the request header
    user-agent: cloudcat
```
## Schema
Schema definitions a data structure.
A schema has the following attributes.
 - type
 - format
 - init
 - rule
 - properties
### Type
The **type** keyword defines the type of property.
Keyword must be one of the six primitive types string.
 - string
 - number
 - integer
 - boolean
 - object
 - array
### Format
The **format** keyword defines the format of property.
Keyword value is same as the **[type](#type)** keyword.
The default formatter converts the string to the specified format type.
If format type is object or array, the string will be deserialized using JSON..
### Init
The **init** keyword defines the initial extract rules.
If property **[type](#type)** isn't **object** or **array** can be omitted.
### Rule
The **rule** keyword defines the property's extract rules.
### Properties
The **properties** keyword defines the property's properties.
If property **[type](#type)** isn't **object** or **array** can be omitted.
### Example
#### String
This schema defines an object with the **string** type properties.
```yaml
title:
  type: string
  rule: { gq: foo }
```
The above configuration can be abbreviated. **Only support the property is string type**.
```yaml
title: { gq: foo }
```
#### Number
This schema defines an object with the **number** type properties.
```yaml
price:
  type: number
  rule: { gq: foo }
```
#### Integer
This schema defines an object with the **integer** type properties.
```yaml
index:
  type: integer
  rule: { gq: foo }
```
#### Boolean
This schema defines an object with the **boolean** type properties.
```yaml
starred:
  type: boolean
  rule: { gq: foo }
```
#### Object
This schema defines an object with the **object** type properties.
```yaml
user:
  type: object
  properties:
    name: { gq: foo }
    star:
      type: integer
      rule: { gq: foo }
```
#### Array
This schema defines an object with the **array** type properties.
```yaml
book:
  type: array
  properties:
    title: { gq: foo }
    price:
      type: number
      rule: { gq: foo }
```
#### Example
HackerNews
```yaml
stories:
  type: array
  init:
    - gq: "#hnmain tbody -> slice(2) -> child('tr:not(.spacer,.morespace,:last-child)')"
      js: |
        items = content.length ? content : []
        items.reduce((acc, v, i, arr) => {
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