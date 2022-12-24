To be completely honest, "probably useless" is the most straightforward answer, but this was an idea I had that I decided to turn into a library in case I somehow need a use for it.

Basically, it's an int datatype at its core, but with configurable limits that it can cycle between. So if you had an array of 6 objects that you wanted to cycle through, you could set up a CInt with a max value of 5, min of 0 and a starting value of your choice (0 for example). Using the incrementer operator, you can go from 0->1->2->3->4->5->0->1 and onwards.

You could solve that problem probably very easily, but I thought this'd be a fun side-project while I'm away over Christmas.