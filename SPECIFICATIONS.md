The Dysfunctional Organization System

The Wacky Widget company has a hierarchical organization. You need to write a program to manage the organization.

SPECIFICATIONS:
 
1. Organization:
   1. There is one president.
   2. The president oversees up to two vice presidents.
   3. Each vice president oversees up to three supervisors.
   4. Each supervisor oversees up to five workers.
2. Employee Name:
   1. Each name is one word regardless of inputting first and last name, meaning John Smith would be saved as one word JohnSmith.
   2. Each name is unique, you cannot hire someone with the same name as someone in the organization.
   3. Names are case sensitive.
3. Hiring Rules:
   1. The only immediate supervisors may hire someone.
   2. There must be a vacancy under the immediate supervisor in the organization.
4. Firing Rules:
   1. Leaves a vacancy in an organization.
   2. Employees may report to a vacant supervisory spot if supervisor was fired.
   3. A person may fire anyone under their role, meaning a vice president can fire a worker under a supervisor they are over.
   4. The president cannot be fired.
5. Quitting Rules:
   1. Anyone can quit, except the president.
6. Layoff Rules:
   1. A layoff has the base rules of firing.
   2. When a layoff occurs, the person being laid off moves to the next closest opening of the same position, if any.
      1. First possible move is under the same supervisor, then under the same vice president and finally under the other vice president.
      2. The order of placement within each of these groups does not matter.
7. Transfer Rules:
   1. The transferring manager has to have responsibility for the destination spot and the source spot of the transfer. This allows only vice presidents and presidents to transfer.
   2. Transfers can only be to the same level. For example, a worker cannot be transferred to a supervisor position.
   3. A vacancy must be open for a transfer to occur.
8. Promoting Rules:
   1. Promotions are initiated by the receiving manager; i.e., the receiving manager will be the person’s new boss.
   2. A vacancy must be open for a promotion to occur.
   3. Employees can only be promoted up one level.
   4. An employee cannot be promoted to a position where they would supervise his or her former peers, at least until the next promotion.
   5. There are no demotions.
   6. No one can be promoted to president.
7. Extra Specs:
   1. The organization will print “vacant” for any supervisory slot that contains any employees underneath. Nothing will be printed if the supervisory slot contains no employees underneath.
   2. If only the president exists in the organization, only the president will be printed. 


Input and Input File Specifications:
Input commands are case sensitive.


This program contains an algorithm that will strip a string of any special characters and spaces to leave only what the program would call a “valid string”. An example would be if: “2948!$^G5830%#@&r  %^$@e&*(897 g” was entered as a name. The algorithm would take it and render it down to “Greg”. This means that each employee will only have one name. Another example would be if John Doe were entered into the system, it will be stored in the organization as JohnDoe.
Another specification about the Dysfunctional Workplace application is that when the file for the organization is being loaded names will be read in and populated from left to right. This means that a file of names will be populated in the following order: President → 1st VP → VP’s 1st Supervisor → Supervisor’s 1st Worker → Supervisor’s 2nd Worker → Supervisor’s 3rd Worker and so forth. Empty lines are ignored. Therefore, an organization file that reads:


McKay


Cameron
Kyle
Nate


will assign McKay as the president, Cameron will be made his 1st VP, Kyle will be under Cameron as Cameron’s first Supervisor, and Nate will be a Worker under Kyle.
