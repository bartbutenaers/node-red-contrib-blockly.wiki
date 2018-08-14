When we want to pass around (Javascript) [objects](https://github.com/bartbutenaers/node-red-contrib-blockly/wiki/Create-an-(Javascript)-object), those objects needs to be converted somehow to texts and back to objects.

For example to store a (Javascript) object in a file, that object needs to be converted to a text.  To load that same object again from the file, the text needs to be converted back to an object.

In Javascript, objects are converted to and from _**JSON strings**_.  JSON stands for Javascript Object Notation, and is a lightweight format to represent an object.  This means that is a very compact format, compared to e.g. XML.

The following animation shows how these steps can be accomplished:
1. An input message arrives with a 'payload' and a 'topic' field.
1. That input message object will be converted to a JSON string.
1. And then that JSON string is converted back to an object.

![blockly_json](https://user-images.githubusercontent.com/14224149/44123447-aadce56c-a028-11e8-8e72-875ce31f62bc.gif)

Remark: in the debug panel it becomes obvious that the JSON is a flat text, while the (Javascript) message object can be nicely expanded to show all its properties and corresponding values.

Messages are passed in Node-RED as (Javascript) objects, not as JSON text!