HTML Layout Api is a way to write HTML code ready to be reused and implemented on a CWML website. 

# The layout especification. 

A Layout is simply an HTML template where you can use variables and others CWML elements. 

This is the basic markuo of a layout: 
```xml
    <layout name="layout-name">
        <output>
            <div>Arbitrary html</div>
        </output>
    <layout>
```

# Supported features in HTML Layouts

* Variables in values and atributes 
* Style Mixins 
* Layout Mixins 
* Arbitraty HTML 
* CWML elements 

# Implement mixins in your CWML distribution 

Layouts are inside an `<layoutCollection>` in an XML document, you most read the documents to extract the collection and then add the parser to the CassandraParser Object. 

you can archive this easily by using Linq To XML. 

The next code is taken from Sadzee Cloud. 
```vbnet
        Public Function ParseHtmlMixin(data As XElement, ctx As CWML.ParseContext) As XElement
        Dim doc As XDocument = XDocument.Parse(code.code)

        Dim elements = From item In doc.<mixinCollection>...<mixin>
                       Select item

        For Each item In elements
            _parser.HtmlMixins.Add(item.@name, item)
            _parser.BlockParsers.Add(item.@name, Function(d, c) As XElement
                                                     Return _parser.ParseHtmlMixin(item, c)
                                                 End Function)
        Next
        End Function
```
And then add the method to parsers dictionary 

```vbnet
_parser.BlockParsers.Add("importLayout", AddressOf ParseHtmlMixin)
```

# Import Syntax
To import a layout collection to CWML code, you can use the following syntax

```xml
<importLayout>Resource</importLayout>
```
# Call Systax 

To call a layout from the CWML code, you can use the following syntax
```xml
<useLayout name="layout-name" /> 
```