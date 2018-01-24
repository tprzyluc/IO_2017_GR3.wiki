test2_comment()


SYNOPSIS

	#include "tests.h"

	void test2_comment(Comment comment);


DESCRIPTION

	The test2_comment() function tests if class pointed to by argument "comment"
	contains required members and checks if they are correctly filled. 

	Required members:
		date: string
		user: string
		messege: string
	Function creates an output which is a description of detected errors.


REFERENCES
	
	S. Prata, Język C++ Szkoła programowania, Wydanie VI,Gliwice, Helion, 2013, ISBN:978-83-246-4336-3, s. 372-391
	L. Miękina, Inżynieria Oprogramowania, Wydawnictwa AGH, Kraków 2009, ISSN 0239-6114, s. 203-206
	https://stackoverflow.com/questions/28748868/c-preprocessor-test-if-class-member-exists