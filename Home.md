Welcome to the IO_2017_GR3 wiki!



commentNotification()

SYNOPSIS

	#include "CommentNotification.h"
	
	void commentNotification(Comment *comment);


DESCRIPTION

	The commentNotification() function initiaizes dialog box with notification about 
        new comment and waits for user to close notification. Displayed dialog box 
        contains folowing informations:
		-creation date 
		-creator name
		-content of comment
	The dialog box provides button with which the user can close notification.

EXAMPLE

	...
	TemporaryComment *comment = new TemporaryComment("Andrzej", "Comment content");
	commentNotification(comment);
	...

