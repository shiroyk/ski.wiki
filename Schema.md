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
use tag declaring the type or format.
```yaml
type: object
properties:
  name: { gq: foo }
  star: !integer { gq: foo } # integer type
  like: !string/boolean { gq: foo } # string type; format boolean
```
### Array
This schema defines an object with the **array** type properties.
```yaml
type: array
properties:
  title: { gq: foo }
  price: !number { gq: foo }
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
  index: !integer
    - gq: .rank
      regex: /[^\d]/
  title: { gq: .titleline>:first-child }
  by: { gq: .hnuser }
  age: { gq: .age }
  comments: !integer
    - gq: .subline>:last-child
      regex: /[^\d]/
```