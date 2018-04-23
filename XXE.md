## Usage

```
let xmlParser = require('xxe');

let xml =  '<?xml version="1.0" encoding="UTF-8"?>' +
           '<root>' +
               '<child foo="bar">' +
                   '<grandchild baz="fizbuzz">grandchild content</grandchild>' +
               '</child>' +
               '<sibling>with content!</sibling>' +
           '</root>';
let xml = xmlParser.parseXml(xml);

let gchild = xmlDoc.get('//grandchild');
console.log(gchild.text()); // grandchild content
```

## Remember

Options not allow, in case needed please see [[contributing]]