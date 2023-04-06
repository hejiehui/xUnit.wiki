# Design goal of xunit editor
The xunit editor wants to privide a wonderful user experience, that creating model is as simple and flexible as possible.

# Create xunit model
Select the location under resources folder, then File -> New -> Xross Unit Model.

## Add node

Click on the desired node type in the toolbar, and then click on the blank space of the target node or strcture you want to add. No need to drag.

For example, to add another processor to a processor chain, you can click on the processor and then click on the blank space between the units of the chain you want to add.

## Modify structure

Sometimes when you want to add new branches or change the original structure to an existing component, you can achieve structural changes through object combination. To do this, click on the desired component on the toolbar, and then click on the place to add it. No need to drag.

For example, clicking Validator in the toolbar and then clicking on any processor/converter (whether it is a single or a combination) can combine both of them into a bibranch.

The specific rules are as follows:

* Validator + Unit = bibranch
* Locator + Unit = branch
* start + Unit = while loop
* end + Unit = do while loop
* procsssor + processor = processor chain
* converter + converter = converter chain
* converter + processor = adapter
* processor + converter = adapter

For example, creating a chain containing a branch, as shown below, there are three methods:
![branch in a chain](https://oscimg.oschina.net/oscnet/up-23d8073b5c7e036a55c247e32e545632c93.png)

* Place a chain in diagram, then click locator, then click the node in the middle of the chain. After that you can add other branches to the top and bottom of that node
* Place a chain in diagram, then click on the branch, and then click anywhere in the chain you want to insert where insersion indicator shows
* Create any branch, click on the margin of the branch to select the entire branch, then click on the processor, and then click on the previously selected branch

If you want to adjust the sequence of the nodes, just drag the node you wan to relocate.

## Adjusting node sequence

Simply drag the existing components to the appropriate location.

* The unit in chain can be dragged back and forth, and can be inserted at any position in the front, back, and center

* The unit in Bibranch can be dragged up and down to adjust the order of true/false branch

* The unit in Branch can be dragged up and down, just like in the chain

## Revise Blueprint

Having such diagram, you can easily optimize, modify and discuss with PM, PD, and QA

![top](https://oscimg.oschina.net/oscnet/up-8ee8812cad5840c2d02cb86dc49cd432e14.png)

## Implement node 

Most xunit components are functional interfaces which are easy to implement and test

![impl](https://oscimg.oschina.net/oscnet/up-b98fdf8c102f1d1da6b64653249a8036e1d.png)

## Configure node

Combining implementation to the system blueprint by configure node attributes

![assigne](https://oscimg.oschina.net/oscnet/up-7d49aaf5378a354bbb61a6256267978424b.png)

# Run with the unit
Using unit factory to load model file, then create designated unit, invoke the giving unit with Context created

![run](https://oscimg.oschina.net/oscnet/up-2e7ed8249698bb3f67d05d0af4efc2084d9.png)