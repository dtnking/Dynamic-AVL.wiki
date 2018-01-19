For removing a node from AVL, if the removed node has child node linking to it, a replacer must be there to take care of the branch of the AVL. If no child is linking it, no replacer is needed. The replacer for the removed node is the one greater than the removed node but is the smallest among all the right-hand sided child of the node. However, there is a case where the removed node does not have right-hand side child, therefore in this case, the replacer will be the left-hand sided child.<br /><br />
Following are the scenarios that change the structure of the tree.<br />
![#00e003ff](https://placehold.it/15/00e003ff/000000?text=+) Working flow of how the removed node affect the _**relative**_ value of other node<br />
![#dd00e0ff](https://placehold.it/15/dd00e0ff/000000?text=+) Working flow of how the removed node affect the _**cummulative**_ value of other node<br />
### Scenario 1 :<br />
In this scenario, the removed node is **7**, since node 7 **has** child linking it, a replacer is needed. The replacer in this case will be **10** which is greater than 7 and it is the smallest among the right child.<br /><br />
![Scenario 1 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete1.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 2 :<br />
Removing : Node 7<br />
Replacer : Node 9<br /><br />
![Scenario 2 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete2.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 3 :<br /><br />
![Scenario 3 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete3.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 4 :<br /><br />
![Scenario 4 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete4.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 5 :<br /><br />
![Scenario 5 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete5.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 6 :<br /><br />
![Scenario 6 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete6.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 7 :<br /><br />
![Scenario 7 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete7.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 8 :<br /><br />
![Scenario 8 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete8.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 9 :<br /><br />
![Scenario 9 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete9.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 10 :<br /><br />
![Scenario 10 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete10.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 11 :<br /><br />
![Scenario 11 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete11.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 12 :<br /><br />
![Scenario 12 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete12.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 13 :<br /><br />
![Scenario 13 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete13.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 14 :<br /><br />
![Scenario 14 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete14.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
### Scenario 15 :<br /><br />
![Scenario 15 :](https://github.com/dtnking/Dynamic-AVL/blob/master/image/scenarioDelete15.svg)<br /><br />
______________________________________________________________________________________________________<br /><br />
