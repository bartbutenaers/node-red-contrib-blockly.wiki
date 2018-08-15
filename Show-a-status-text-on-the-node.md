The node status provides a lot of information to the user (in the flow editor).  For example:

![blockly_status_example](https://user-images.githubusercontent.com/14224149/44117884-d1b715fe-a014-11e8-985e-73fe94e44942.png)

The node status consists of three properties:
* **text**: a short textual description (under <20 characters).
* **fill**: the color of the status icon (red, green, yellow, blue or grey).
* **shape**: the shape of the status icon (ring or dot).

The following animation shows how to display an error in the blockly node's status:

![blockly_status](https://user-images.githubusercontent.com/14224149/44117917-ebb216a2-a014-11e8-9877-b93efe60a0b8.gif)

The status will remain unchanged, until a new status is displayed or the flow is redeployed.  However it is possible to **remove the current status** from the node, by setting an empty status text or no status text.

The following animation shows how to accomplish these steps:
1. Show a blue status text when the input message payload is '_true_', and show a yellow status text when the payload is '_false_'.
1. Afterwards change it to remove the node status when payload is '_false_', by using an empty text block as status text.
1. Afterwards change it again to remove the node status when payload is '_false_', by using nothing as status text.

![blockly_status_clear](https://user-images.githubusercontent.com/14224149/44177356-e6857780-a0ed-11e8-8b68-acefd6db6bb7.gif)
