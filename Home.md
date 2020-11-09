The Dysfunctional Organization System

The Wacky Widget company has a hierarchical organization. You need to write a program to manage the organization.

SPECIFICATIONS:
 
Organization:
There is one president.
The president oversees up to two vice presidents.
Each vice president oversees up to three supervisors.
Each supervisor oversees up to five workers.
Employee Name:
Each name is one word regardless of inputting first and last name, meaning John Smith would be saved as one word JohnSmith.
Each name is unique, you cannot hire someone with the same name as someone in the organization.
Names are case sensitive.
Hiring Rules:
The only immediate supervisors may hire someone.
There must be a vacancy under the immediate supervisor in the organization.
Firing Rules:
Leaves a vacancy in an organization.
Employees may report to a vacant supervisory spot if supervisor was fired.
A person may fire anyone under their role, meaning a vice president can fire a worker under a supervisor they are over.
The president cannot be fired.
Quitting Rules:
Anyone can quit, except the president.
Layoff Rules:
A layoff has the base rules of firing.
When a layoff occurs, the person being laid off moves to the next closest opening of the same position, if any.
First possible move is under the same supervisor, then under the same vice president and finally under the other vice president.
The order of placement within each of these groups does not matter.
Transfer Rules:
The transferring manager has to have responsibility for the destination spot and the source spot of the transfer. This allows only vice presidents and presidents to transfer.
Transfers can only be to the same level. For example, a worker cannot be transferred to a supervisor position.
A vacancy must be open for a transfer to occur.
Promoting Rules:
Promotions are initiated by the receiving manager; i.e., the receiving manager will be the person’s new boss.
A vacancy must be open for a promotion to occur.
Employees can only be promoted up one level.
An employee cannot be promoted to a position where they would supervise his or her former peers, at least until the next promotion.
There are no demotions.
No one can be promoted to president.
Extra Specs:
The organization will print “vacant” for any supervisory slot that contains any employees underneath. Nothing will be printed if the supervisory slot contains no employees underneath.
If only the president exists in the organization, only the president will be printed. 

Input and Input File Specifications:
Input commands are case sensitive.

This program contains an algorithm that will strip a string of any special characters and spaces to leave only what the program would call a “valid string”. An example would be if: “2948!$^G5830%#@&r  %^$@e&*(897 g” was entered as a name. The algorithm would take it and render it down to “Greg”. This means that each employee will only have one name. Another example would be if John Doe were entered into the system, it will be stored in the organization as JohnDoe.
Another specification about the Disfunctional Workplace application is that when the file for the organization is being loaded names will be read in and populated from left to right. This means that a file of names will be populated in the following order: President → 1st VP → VP’s 1st Supervisor → Supervisor’s 1st Worker → Supervisor’s 2nd Worker → Supervisor’s 3rd Worker and so forth. Empty lines are ignored. Therefore, an organization file that reads:

McKay

Cameron
Kyle
Nate

will assign McKay as the president, Cameron will be made his 1st VP, Kyle will be under Cameron as Cameron’s first Supervisor, and Nate will be a Worker under Kyle. 
