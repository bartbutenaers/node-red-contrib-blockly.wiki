The node status provides a lot of information to the user (in the flow editor).  For example:

![blockly_status_example](https://user-images.githubusercontent.com/14224149/44117884-d1b715fe-a014-11e8-985e-73fe94e44942.png)

The node status consists of three properties:
* **text**: a short textual description (under <20 characters).
* **fill**: the color of the status icon (red, green, yellow, blue or grey).
* **shape**: the shape of the status icon (ring or dot).

The following animation shows how to display an error in the blockly node's status:

![blockly_status](https://user-images.githubusercontent.com/14224149/44117917-ebb216a2-a014-11e8-9877-b93efe60a0b8.gif)

The status will remain unchanged, until a new status is displayed or the flow is redeployed.