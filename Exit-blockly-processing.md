Sometimes it is required to exit the Blockly processing: under certain circumstances, the remaining of the blocks shouldn't be executed anymore.  Node-RED allows you to exit and send an output message in a single statement.

The following animation shows how accomplish those steps:
1. At the start a warning '_processing started_' need to be logged.
1. Then the processing should stop, and the input message needs to be send to the output.
1. The last warning '_processing ended_' should **_not _**be logged, since the processing has ended in the previous step.

![blockly_return](https://user-images.githubusercontent.com/14224149/44122116-c472f300-a022-11e8-9869-fa0d73bc9132.gif)