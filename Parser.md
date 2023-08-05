**Parser** is used to parse the rules.
The following parsers are built in:
 - [gq](#gq)
 - [js](#js)
 - [json](#json)
 - [regex](#regex)
 - [xpath](#xpath)
# gq
**gq** depends on the [Goquery](https://github.com/PuerkitoBio/goquery) library.
## Syntax
**gq** syntax consists of selectors and functions and is separated by **->**.
```yaml
{ gq: '#hnmain tbody -> slice(2) -> join('')' }
```
## Build in functions
### Get
Get returns the value associated with this [[Context|context]] for key.
```yaml
{ gq: get(titleText) }
```
### Set
Set value associated with key to the [[Context|context]].
The first argument is the key, and the second argument is value.
If the value is present will store the previous execute result.
```yaml
{ gq: .title -> text -> set(titleText) }
```
### Text
Text gets the combined text contents of each element in the set of matched
elements, including their descendants.
```yaml
{ gq: .body -> text }
```
### Join
Join the text with the separator, if not present separator uses the default separator ", ".
```yaml
{ gq: .tag -> join(' - ') }
```
### Attr
Attr gets the specified attribute's value for the first element in the Selection.
The first argument is the name of the attribute, the second is the default value.
```yaml
type: array
properties:
  name: { gq: .img -> attr(title) }
  img: { gq: .img -> attr(src, 'http://localhost/noimage') }
```
### Href
Href gets the href attribute's value, if URL is not absolute get the base URL from context
and return the absolute URL.
```yaml
{ gq: a -> href }
```
### Html
Html the first argument is outer.
If true returns the outer HTML rendering of the first item in
the selection - that is, the HTML including the first element's
tag and attributes, or gets the HTML contents of the first element
in the set of matched elements. It includes text and comment nodes.
```yaml
{ gq: .body div -> html }
```
### Prev
Prev gets the immediately preceding sibling of each element in the Selection.
If present selector gets all preceding siblings of each element up to but not
including the element matched by the selector.
```yaml
{ gq: ul:last-child -> prev }
```
### Next
Next gets the immediately following sibling of each element in the Selection.
If present selector gets all following siblings of each element up to but not
including the element matched by the selector.
```yaml
{ gq: ul:first-child -> next }
```
### Slice
Slice reduces the set of matched elements to a subset specified by a range
of indices. The start index is 0-based and indicates the index of the first
element to select. The end index is 0-based and indicates the index at which
the elements stop being selected (the end index is not selected).

If the end index is not specified reduces the set of matched elements to the one at the
specified start index.

The indices may be negative, in which case they represent an offset from the
end of the selection.
```yaml
type: object
properties:
  element1: { gq: ul li -> slice(3) }
  element2: { gq: ul li -> slice(3, 6) }
  element3: { gq: ul li -> slice(-1) }
```
### Child
Child gets the child elements of each element in the Selection.
If present the selector will return filtered by the specified selector.
```yaml
type: object
properties:
  element1: { gq: .body -> child }
  element2: { gq: .body -> child(.title) }
```
### Parent
Parent gets the parent of each element in the Selection.
If present the selector will return filtered by a selector.
```yaml
type: object
properties:
  element1: { gq: .title -> parent }
  element2: { gq: .title -> parent(.body) }
```
### Parents
Parents get the ancestors of each element in the current Selection.
If present the selector will return filtered by a selector.
```yaml
type: object
properties:
  element1: { gq: li -> parents }
  element2: { gq: li -> parents(ul) }
```
# Js
**js** depends on the [goja](https://github.com/dop251/goja) library.
## Global Modules
- [require](#require)
- [console](#console)
- [fetch](#fetch)
### Require
js module **require** implements the CommonJS modules require.
**require** can load under node_modules directory module files and remote modules.
```js
const localLodash = require("lodash");
console.log(localLodash.VERSION);
const remoteLodash = require("https://cdn.jsdelivr.net/npm/lodash@4.17.21/lodash.min.js");
console.log(remoteLodash.VERSION);
```
### Console
console is a tool which is mainly used to log information.
```js
console.log("%s test", 1);
```
## Build in Modules
These modules can be imported by cloudcat/*
- [cache](#cache)
- [cookie](#cookie)
- [http](#http)
- [crypto](#crypto)
- [encoding](#encoding)
### Cache
**cache** is used to store data.
```js
const cache = require('cloudcat/cache');
cache.set("cache1", "1");
cache.del("cache1");
cache.get("cache2");
cache.setBytes("cache3", new Uint8Array([50]));
cache.getBytes("cache3");
```
### Cookie
**cookie** manages storage and use of cookies in HTTP requests.
```js
const cookie = require('cloudcat/cookie');
cookie.set("https://github.com", "max-age=3600;");
cookie.get("https://github.com");
cookie.del("https://github.com");
```
### HTTP
**http** fetch resources across the network and return a response object.
list of method:
 - get
 - post
 - put
 - delete
 - patch
 - head
```js
const http = require('cloudcat/http');
const url = "http://localhost";

console.log(http.get(url).text());

console.log(http.post(url).arrayBuffer());

console.log(http.get(url, { headers: { "User-Agent": "cloudcat" } }).json());

const res = http.head(url);
console.log(res.ok);
console.log(res.headers);
console.log(res.status);

http.post(url, { body: {'dark': 'o'} }); // application/json

http.post(url, { body: new URLSearchParams({'key': 'foo'}) }); // application/x-www-form-url

http.post(url, { body: new FormData({"name": "foo", "file": new Uint8Array([226, 153, 130, 239, 184, 142])}) }); // multipart/form-data

http.get(url, { proxy: "http://localhost"  }); // proxy
```
### Fetch
**Fetch** fetch resources across the network and return a promise object.
```js
const url = "http://localhost";

fetch(url, { method: 'custom' }).then(res => console.log(res));

fetch(url, { proxy: "http://localhost" }).then(res => console.log(res));

fetch(url, { signal: AbortSignal.timeout(500) }); // request timeout 500ms

const controller = new AbortController();
fetch(url, { signal: controller.signal }).catch(e => {});
controller.abort(); // abort the request
console.log(controller.reason);

fetch(url, { method: 'POST', body: new Uint8Array([97]) })
.then(res => res.text())
.then(body => console.log(body));

fetch(url, { method: 'PUT', body: new URLSearchParams({'key': 'holy', 'value': 'fa'}), headers: {"id": 1} })
.then(res => res.text())
.then(body => console.log(body));
```
### Crypto
**crypto** collects common cryptographic algorithms.
return an **Encoder** after decryption of encryption.
It has the following methods, encode the result to:
 - base64
 - base64url
 - base64rawurl
 - hex
 - string
 - binary
#### AES
```js
const crypto = require('cloudcat/crypto');
let key = "1111111111111111";
let iv = "1111111111111111";
let text = "hello aes";
let aes = crypto.aes(key, iv, 'AES/ECB/PKCS5');
let result = aes.encrypt(text);
aes.decrypt(result.binary()).string();
```
#### DES
```js
const crypto = require('cloudcat/crypto');
let key = "11111111";
let iv = "11111111";
let text = "hello des";
let des = crypto.des(key, iv, 'DES/CBC/PKCS5');
let result = des.encrypt(text);
des.decrypt(result.binary()).string();
```
#### TripleDES
```js
var key = "111111111111111111111111";
var text = "hello des";
var des = crypto.tripleDes(key, null, 'TripleDES/CBC/PKCS5');
var result = des.encrypt(text);
des.decrypt(result.binary()).string();
```
#### HMAC
```js
const crypto = require('cloudcat/crypto');
crypto.hmac(algorithm, "a secret", "some data to hash").hex();
```
#### MD4
```js
const crypto = require('cloudcat/crypto');
crypto.md4("hello world").hex();
```
#### MD5
```js
const crypto = require('cloudcat/crypto');
crypto.md5("hello world").hex();
```
#### RandomBytes
```js
const crypto = require('cloudcat/crypto');
crypto.randomBytes(5);
```
#### Ripemd160
```js
const crypto = require('cloudcat/crypto');
crypto.ripemd160("hello world").hex();
```
#### Sha1
```js
const crypto = require('cloudcat/crypto');
crypto.sha1("hello world").hex();
```
#### Sha256
```js
const crypto = require('cloudcat/crypto');
crypto.sha256("hello world").hex();
```
#### Sha384
```js
const crypto = require('cloudcat/crypto');
crypto.sha384("hello world").hex();
```
#### Sha512
```js
const crypto = require('cloudcat/crypto');
crypto.sha512("hello world").hex();
```
#### Sha512_224
```js
const crypto = require('cloudcat/crypto');
crypto.sha512_224("hello world").hex();
```
#### Sha512_256
```js
const crypto = require('cloudcat/crypto');
crypto.sha512_256("hello world").hex();
```
### Encoding
**encoding** collects common encoding algorithms.
#### Base64
```js
const encoding = require('cloudcat/encoding');
encoding.base64.encode('dankogai'); // ZGFua29nYWk=
encoding.base64.encode('dankogai', true); // ZGFua29nYWk skip padding
encoding.base64.encode('小飼弾'); // 5bCP6aO85by+
encoding.base64.encodeURI('小飼弾'); // 5bCP6aO85by-
encoding.base64.decode('5bCP6aO85by+'); // 小飼弾
encoding.base64.decode('5bCP6aO85by-'); // 小飼弾
// note .decodeURI() is unnecessary since it accepts both flavors
```
## Environment variables
### Content
**content** is the result of the previous parser execution.
### Cat
**cat** is the [[Context|context]] of the task, it has the following methods:
- log
- getVar
- setVar
- clearVar
- cancel
- getString
- getStrings
- getElement
- getElements
#### log
log information to the task context.
#### getVar, setVar, clearVar, cancel
see [[Context|context]]
#### getString
getString gets the string of the content with the given arguments.
```js
let content = `<ul><li>1</li><li>2</li></ul>`;
cat.getString('gq', 'ul li', content);
// output 1\n2
```
#### getStrings
getStrings gets the strings of the content with the given arguments.
```js
let content = `<ul><li>1</li><li>2</li></ul>`;
cat.getStrings('gq', 'ul li', content);
// output ["1", "2"]
```
#### getElement
getElement gets the element of the content with the given arguments.
```js
let content = `<ul><li>1</li><li>2</li></ul>`;
cat.getString('gq', 'ul li', content);
// output "<li>1</li>\n<li>2</li>"
```
#### getElements
getElements gets the elements of the content with the given arguments.
```js
let content = `<ul><li>1</li><li>2</li></ul>`;
cat.getString('gq', 'ul li', content);
// output ["<li>1</li>", "<li>2</li>"]
```
## Example
```yaml
type: string
rule:
  - gq: "#hnmain tbody -> slice(2) -> child('tr:not(.spacer,.morespace,:last-child)')"
    js: |
      content?.reduce((acc, v, i, arr) => {
        if (i % 2 === 0) {
          acc.push(arr.slice(i, i + 2).join(''));
        }
        return acc;
      }, [])
```
# JSON
**json** depends on the [ojg](https://github.com/ohler55/ojg) library.
## Example
```yaml
{ json: $.store.book[0].author }
```
# Regex
**regex** depends on the [regexp2](https://github.com/dlclark/regexp2) library.
## Syntax
**regex** syntax consists of find and replace and optional flags, separated by **/**.
The following syntax is to find a to z replacing three characters with 1 starting from the third and ignore case.
```
/[a-z]/1/i{3,3}
```
The available flags are:
- i Ignore case
- m Multiple line
- n Explicit capture
- c Compiled
- s Single line
- x Ignore pattern whitespace
- r Right to left
- d Debug
- e ECMAScript
- u Unicode
## Example
```yaml
type: object
properties:
  author:
    - json: $.store.book[0].author
      regex: /[a-z]/1/i{3,3}
  price:
    - json: $.store.book[0].price
      regex: /[^\d]/
```
# Xpath
**xpath** depends on the [htmlquery](https://github.com/antchfx/htmlquery) and [xpath](https://github.com/antchfx/xpath) library.
## Example
```yaml
{ xpath: '//div[@id="main"]/div[contains(@class, "row")]/text()' }
```