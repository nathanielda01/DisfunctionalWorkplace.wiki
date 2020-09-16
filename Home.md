The Dysfunctional Organization System

The Wacky Widget company has a hierarchical organization. You need to write a program to manage the organization.

The requirements are as follows:

1. The hierarchy or the organization is as follows:
    1. There is one president.
    1. The president oversees up to two vice presidents.
    1. Each vice president oversees up to three supervisors.
    1. Each supervisor oversees up to five workers.
1. Each employee has a unique name. They don’t bother with employee numbers. You can’t hire someone with the same name as anybody else in the company.
    1. It isn’t specified whether the names are just first names, or first names and last names. It’s up to you to decide.
1.	People get hired. The rules for hiring are as follows:
    1. The immediate supervisor may hire someone.
    1. There must be a vacancy at that place in the organization.
1. People get fired.
    1. This leaves a vacancy in an organization.
    1. This means that people sometimes report to a vacant position.
    1. A person may fire only somebody in his or her hierarchy. This means, of course, that the president cannot get fired.
1. Some people quit.
    1. But the president never quits.
1. People sometimes get laid off.
    1. A layoff is just like a firing in who can do it.
    1. If there is a comparable opening elsewhere in the company, the person moves there.
    1. It must be the closest possible move:
        1. A worker’s first preference would be in the same supervisory group, then in the same vice presidential group, then in the other vice presidential group.
        1. Within a given group, the placement doesn’t matter.
1. People may transfer.
    1. A manager who has responsibility for both the destination spot and the source spot may initiate the transfer. This means that only the vice presidents and president may initiate transfers. A vice president may transfer workers or supervisors within his or her organization.  The president can transfer anybody.
    1. Transfers are to the same level.
    1. There must be a vacancy for a person to get transferred.
1. People occasionally get promoted.
    1. Promotions are initiated by the receiving manager; i.e., the receiving manager will be the person’s new boss.
    1. Of course, there must be a vacancy.
    1. Promotions are always one level.
    1. A promotion must be to a different organization. This means that as a result of a promotion, the new manager may not supervise his or her former peers. (Well, until the next transfer …)
    1. There are no demotions.
    1. For several obvious reasons, nobody ever gets promoted to president.
1. Provide the capability to read in the initial organization from a file.
1. You will provide a set of commands to your program for doing the activities above. Obviously, it will provide the appropriate feedback.
1. There will also be a way to display the current organization.
    1. Have some way of showing that supervisory positions are vacant.
    1. Do not display vacancies for worker vacancies, or for supervisors at any level if the entire organization below is also vacant. Taken to an extreme, if everybody except the president leaves, the organization chart will show just the president.
    1. I recommend something like this:

President: Bob
	Vice President: Carol
		Supervisor: Ted
			Worker: Alice
			Worker: Wolfgang
			Worker: Adolph
		Supervisor: Pellas
			Worker: Melissande

And so on.
