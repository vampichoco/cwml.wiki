CWML is a compiler that takes sematic XML and produces standard HTML5 output. 
For this work to be completed, CWML has a flexible core that can be customized bie Block Api. 

a block, is an XML input element, for example 
`<book></book>`

any block is parsed using a block parser. A block parser in CWML is programmed using a Method, so any block parser is actually a method. 

The parser, has in memory a dictionary(Dictionary<string, Func<XElement, CWML.ParseContext, Xelement>>) of methods, the key most be the name of the Code Block, i.e "book", and the value most be a Func<XElement, CWML.ParseContext, XElement> 

you can create a simple block parser with this syntax. 
`Parsers.Add("book" (d,c) => {XElement div = new XElement(); div.SetValue(d.Value); return div;});`