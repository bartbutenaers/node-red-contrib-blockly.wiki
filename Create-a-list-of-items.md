A list of items can be created, which allows you to handle the items as a single (list) item.  There are several options available to create such a list.

In the most simple case, a list is needed where all items have the **same value**.  The following animation shows how create a list that contains five items, which all have the same value 'myItem':

![blockly_list_repeat](https://user-images.githubusercontent.com/14224149/44193593-b365d700-a133-11e8-8885-13fa932376e0.gif)

Another case is a list that contains a known number of **fixed** items.  The following animation shows how to create a list with four items '_value 1_', '_value 2_', '_value 3_' and '_value 4_':

![blockly_list_empty](https://user-images.githubusercontent.com/14224149/44193284-9f6da580-a132-11e8-9716-1d39f989829f.gif)

When you have a text containing a list of items, it is possible to create a list from that text.  In between the values there will be some text, that separates the individual items.  That separating text is called the **separator** or **delimiter**.  For example in '_value1;value2;value3_', the '**;**' character will be the delimiter. 

The following animation shows how to create a list starting from a text '_value 1#value 2#value 3_', using a '#' character as delimiter:

![blockly_list_text](https://user-images.githubusercontent.com/14224149/44193906-c1682780-a134-11e8-8c9b-672381917aef.gif)

In the dropdown there is another option available to do the reverse, i.e. create a text (with a specified delimeter) from a list.