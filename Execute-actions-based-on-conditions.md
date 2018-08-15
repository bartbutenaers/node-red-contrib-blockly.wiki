Often it is required to execute some (conditional) statements when a **_condition_** is fullfilled:

> **IF** a condition evaluates to true, we will **DO** some things.

Optionally other statements can be executed when the condition is not fullfilled:

> **IF** a condition evaluates to true, we will **DO** some things.  **ELSE** we will **DO** other things.

The following animation shows how we can have our actions depend on the payload of the input message (msg):
1. When the payload contains '_true_', we will log a warning '_true received_'.
1. When the payload contains another value (e.g. '_false_'), we will log a warning '_false received_'.

![blockly_condition](https://user-images.githubusercontent.com/14224149/44135418-42a410ba-a069-11e8-9d0f-c52b0556e54f.gif)

It is also possible to do some things when **multiple conditions** are fullfilled.  The following animation shows how to execute statements if myVariable contains '_value _1' or '_value2_':

![blockly_condition_or](https://user-images.githubusercontent.com/14224149/44157473-d4d2ae80-a0b2-11e8-81c0-50b8f0d4ec98.gif)

You can add as much **ELSE** statements as you want.  Moreover an **ELSE IF** can be added if _another condition_ should be fullfilled before executing the statements in that ELSE part.  However the result might become _messy_ if the same input data is checked multiple times.  For example:

![image](https://user-images.githubusercontent.com/14224149/44136233-4abfe10e-a06c-11e8-8709-455438184e22.png)

In that case it might be better to use the **switch block**, where the input value needs to be specified only once.  Depending on the different values, different actions will be taken:

![blockly_switch](https://user-images.githubusercontent.com/14224149/44136398-f905cad0-a06c-11e8-8b8c-7c5489bddea5.gif)