# Parsing

There are [two bit ordering mode](http://en.wikipedia.org/wiki/Bit_numbering)
 - **LSB0** - the least significant bit is the bit 0, it is the default Java mode and JBBP uses the mode by default
 - **MSB0** - the most significant bit is the bit 0 

JBBP allows both the mode but it should be defined once before operations over parsing or packing operations, the mode is provided by [com.igormaznitsa.jbbp.io.JBBPBitOrder](https://github.com/raydac/java-binary-block-parser/blob/master/src/main/java/com/igormaznitsa/jbbp/io/JBBPBitOrder.java) enum which contains predefined values. To define the bit order for parsing operations, you can just define the bit order during a parser preparation, like as in the example:
```Java
JBBPParser.prepare("byte;", JBBPBitOrder.MSB0);
```
# Packing

For pack operations you can send the value through a BeginBin() command of the DSL:
```Java
JBBPOut.BeginBin(JBBPBitOrder.MSB0).Int(512).End().toByteArray();
```
Just remember that the bit ordering can be defined only once before operations and it is impossible to parse block field with different bit order for each field. 