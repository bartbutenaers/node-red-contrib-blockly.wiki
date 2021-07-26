Sometimes information need to be stored (in Node-RED memory), to have that information available:
* At a later moment in time.
* In another node.

Node-RED offers 3 locations (in Node-RED memory) where the information can be stored:
* **Node**: for information that needs to be available only to the node that stored the value
* **Flow**: for information that needs to be available for all nodes on the same flow (i.e. same tabsheet in the flow editor)
* **Global**: for information that needs to be available for all nodes

The following animation shows how to accomplish these steps:
1. Create a property '_myFlow_' on flow memory with value '_flowValue_'.
1. Create a property '_myGlobal_' on flow memory with value '_globalValue_'.
1. Create a property '_myNode_' on flow memory with value '_nodeValue_'.

![blockly_object_demo](https://user-images.githubusercontent.com/14224149/127049257-574269c7-0d29-4a1d-b76b-716e92d8d2b0.gif)

Remark: the node memory is also called '_**context**_'.