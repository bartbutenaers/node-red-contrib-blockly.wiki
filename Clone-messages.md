Caution: This topic is rather _**advanced**_, and will not be useful for all users!

When forwarding the input message (msg) to the outputs of the blockly node, it is it some circumstances advised to clone the message before sending it:
* When the same input message is resend **_multiple times_** to the same output.  This will be the case when the resend-block is used inside some loop-block.
* When the same input message is send to **_different outputs_**.
When the message wouldn't be cloned, strange effects will occur (since multiple other nodes in the flow will be able to change that same output message simultaneously).

The following animation shows how the same input message can _**safely **_be sent to multiple outputs, by cloning the input message:

![blockly_clone](https://user-images.githubusercontent.com/14224149/44121199-601c8da6-a01f-11e8-80b8-7086a80a63f7.gif)