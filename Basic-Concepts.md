The conversion process is set up in nodes, in a tree like structure. 
The original text is send as input into the root node.
Each node has a text context, and a target object context. 
The root node has its text context set to the original incoming text, and its target context set to an instance of the target object type.
Starting at the root node, the following steps are followed:

The original input text becomes the input context of the root node.

If the Constant field is set on the node, the value of this field becomes the text context of this node.

If the FromVariable field is set, search the current node for that variable. If it is not found on the current node, search upwards in the tree for a variable of the same name. If the variable is not set, do nothing. If the variable is found, set the text context of the current node to the variables value.

If the Pattern field is set on a node, the regular expression is run against the current text context of the node. Whatever matches this regex then becomes the the text context of the current node. 
Dot net regular expressions support named captured groups. (https://docs.microsoft.com/en-us/dotnet/standard/base-types/grouping-constructs-in-regular-expressions#named_matched_subexpression)
For every named capture group, a variable is created with the same name as the capture group, and added to a list of variables on the current node. The value of the variable will now be the value of the capture group. If the FromVariable field is set, and a named capture is found with that name, the content of that named capture now becomes the text context of the current node.

If the Process field is set, take the current text context of the current node, and send it through the processors specified. The result becomes the new text context of the current node.

If the TargetVariable field is set, and a variable with that name does not exist on this node, create one with that name, and set its value to the current text context of the current node. If the variable already exists, the Setter field is taken into account when updating it. If the variables value was "old value", and the current text context is "new value", and the setter is "|OLD| |NEW|", the variable will become "old value new value". If the Setter field is not set, the variables value is simply overwritten with the text context.




 
