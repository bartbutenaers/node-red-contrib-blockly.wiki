Advanced 
How to implement the shorcut JavaScript method of setting a default value to something that hasn't been set e.g
var1 = msg.payload || 'default' type construct

This can be done explicitly by testing if the property exists and then check to see if it is 0, an empty string or boolean false value

![](https://aws1.discourse-cdn.com/business6/uploads/nodered/original/3X/e/e/ee0cfdf921fcb6bea6982960a6dc0e42212027ad.jpeg)

but can also be done more compactly by utilising the JavaScript function block

![](https://aws1.discourse-cdn.com/business6/uploads/nodered/original/3X/8/d/8d73476a95a5f31ed196135ca03ad852cca6fd74.png)

