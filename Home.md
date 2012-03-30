# Libxmljs

LibXML bindings for  [node.js](http://nodejs.org/)

    var libxmljs = require("libxmljs");
    var xml =  '<?xml version="1.0" encoding="UTF-8"?>' +
               '<root>' +
                   '<child foo="bar">' +
                       '<grandchild baz="fizbuzz">grandchild content</grandchild>' +
                   '</child>' +
                   '<sibling>with content!</sibling>' +
               '</root>';

    var xmlDoc = libxmljs.parseXmlString(xml);

    // xpath queries
    var gchild = xmlDoc.get('//grandchild');

    console.log(gchild.text());  // prints "grandchild content"

    var children = xmlDoc.root().childNodes();
    var child = children[0];

    console.log(child.attr('foo').value()); // prints "bar"

## API

* [[Libxmljs]]
* [[XmlDocument]]
* [[Element]]
* [[Attribute]]
* [[Namespace]]
* [[HtmlDocument]]
* [[Parser]]
* [[SaxParser]]
* [[SaxPushParser]]
* [[SyntaxError]]

Check out some examples on parsing and building xml documents below.

### Builder

There are two main ways to use the builder. The first:

    var doc = new libxml.Document(function(n) {
      n.node('root', function(n) {
        n.node('child', {foo: 'bar'}, function(n) {
          n.node('grandchild', {baz: 'fizbuzz'}, 'grandchild content');
        });
        n.node('sibling', 'with content!');
      });
    });

Calling doc.toString() will yield the following XML:

    <?xml version="1.0" encoding="UTF-8"?>
    <root>
        <child foo="bar">
            <grandchild baz="fizbuzz">grandchild content</grandchild>
        </child>
        <sibling>with content!</sibling>
    </root>

The other way is through chaining (indentation is meant to represent location in the tree):

    var doc = new libxml.Document();
      doc.node('root')
        .node('child', {foo: 'bar'})
          .node('grandchild', {baz: 'fizbuzz'}, 'grandchild content')
        .parent()
      .parent()
        .node('sibling', 'with content!');

This will yield the same results.

### Parsing

    var doc = libxml.parseXmlString([xmlString]);

#### SAX Parsing

SAX parsing objects are event emitters and callbacks can be connected in typical node.js fashion.

    var parser = new libxml.SaxParser();

    parser.on('startDocument', ...);
    parser.on('startElement', ...);

There is also a shorthand syntax for adding event callbacks during parser creation.

    var parser = new libxml.SaxParser({
      startDocument: function() {...},
      endDocument: function() {...},
      startElementNS: function(elem, attrs, prefix, uri, namespaces) {...},
    });

    // parse a string
    parser.parseString([xmlString]);

#### SAX Push Parsing

Push parsers are created the same way DOM parsers are, but take input a chunk at a time:

    var parser = new libxml.SaxPushParser();

    // connect any callbacks here

    while(xmlChunk) {
      parser.push(xmlChunk);
    }

