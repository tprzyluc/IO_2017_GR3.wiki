commentNotification()

SYNOPSIS

	#include "CommentNotification.h"
	
	void commentNotification(Comment *comment);


DESCRIPTION

	The commentNotification() function initiaizes dialog box with notification about new 
	comment and waits for user to close notification. Displayed dialog box contains 
	folowing informations:
		-creation date 
		-creator name
		-content of comment
	The dialog box provides button with which the user can close notification.


EXAMPLE

	...
	Comment *comment = new Comment("Andrzej", "Comment content");
	commentNotification(comment);
	...


REFERENCES

	Windowa Dev Center
	https://msdn.microsoft.com/en-us/library/windows/desktop/ms644996(v=vs.85).aspx (dostęp: 10.01.2018)

