
# Index format 

The index for a segment is structured hierarchically. 
  * The term index (*.tix) where each term is mapped to its ocurrences
  * Occurence index (*.oix) where each occurrence is mapped to their positions 
  * Position index (*.pix) lists each position a word appears in a document

## Term index

  The term index stores the words and the occurrence pointer sequentially, 
  order ascendingly. Common prefixes are shared from previous words. 

    <prefix length><suffix length><term><num occs><occ pointer>
    
    prefix ::= varint, denotes the shared part from the previous term
    suffix ::= varint, denotes the length of the actual term (modulo suffix) stored
    term   ::= bytearray, utf-8 encoded byte sequence denoting the actual term
    num occs ::= the number of occurrences for the term 
    occ pointer :: varint, an offset into the occurrence index

## Occurrence index 
  
  Stores the actual occurrences

    <docid><num pos><pos pointer>
    docid ::= document id where the term occurred
    num pos ::= varint, number of positions belonging to this occurrence
    pos pointer ::= varint, pointer into the position index 

## Position index   
  Stores the actual positions 
    
    <pos> ::= varint, position in the document
