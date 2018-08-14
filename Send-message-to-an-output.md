A message can be send to the blockly node's output port.  That message will travel along wires in the flow to other nodes.

By default the blockly node has a single output port, but extra outputs can be specified if required.

The following animation shows how to accomplish these steps:
1. Specify that the blockly node needs to have 3 output ports.
1. Send the input message (msg) to the second output port.
1. Check in the debug panel that the message has been send to this output number 2.

![blockly_send](https://user-images.githubusercontent.com/14224149/44118257-ce0428d8-a015-11e8-83f7-f5b05fe7024f.gif)

**Output labels** can be specified if required, which provide some information the outputs.  The following animation marks the first output for errors, the second output for warnings and the third output for info:

![blockly_output_labels](https://user-images.githubusercontent.com/14224149/44118649-23504956-a017-11e8-9d8e-100e2da7ce5b.gif)

Watch out that the specified output number (to which the message needs to be send), doesn't exceed the number of available outputs on the blockly node.  Otherwise an error will be generated.  The following animation shows what happens when you try to send a message to output 4, while only 3 outputs are available:

![blockly_outputs_overflow](https://user-images.githubusercontent.com/14224149/44118851-aff38d64-a017-11e8-9bd1-f803cb3a43ca.gif)

In the first example above, the input message (msg) will be forwarded to the output port.  In most use cases however:
* The input message (msg) will be updated, before sending it to the output.  The following animation shows how to update the payload field of the input message to '_my payload_':

  ![blockly_send_updated](https://user-images.githubusercontent.com/14224149/44119484-ad6774aa-a019-11e8-9748-1148022102ff.gif)

* A new output message will be created from scratch.  The following animation shows how to create a new output message with a '_payload_' field (with value '_myPayload_') and a '_topic_' field (with value '_myTopic_'):

  ![blockly_send_new](https://user-images.githubusercontent.com/14224149/44119755-6b2da702-a01a-11e8-9266-eea8b5dbbb54.gif)