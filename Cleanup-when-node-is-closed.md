When the blockly node is being closed, it might be necessary e.g. to cleanup some stuff.  The node will be closed when the flow is being deployed.

The following animation shows how to log a warning when the node is being closed:

![blockly_on_close](https://user-images.githubusercontent.com/14224149/44121343-e73c95a6-a01f-11e8-983b-aff53e6153bb.gif)

Remark: in this animation you will see that nothing will be logged at the first deploy.  That is normal since we are deploying our Blockly code, which means our Blockly code is not running yet.  Then a single input message is required to execute our Blockly node once, to register our 'on-close' handler.  From then on the warning will be logged at every deploy.