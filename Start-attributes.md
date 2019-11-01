The parser won't start the process unless it find an attribute that implements IStartAttribute (which is internal in 1.1.0, but will be public later on).

Start attribute receives actual* root node of the document