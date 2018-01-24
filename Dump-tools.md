SYNOPSIS
 
	> #include "dump.h"
	

DESCRIPTION
       >  void dump(string str, bool debug)
> 	Dump is a tool to show strings in special frames. This causes clean view in the terminal. 
>         If debug = true - dump will be shown
>         if debug = false - dump will be hidden.

        
EXAMPLE 
       >  void ("Starting test for checking task", true)

>         ************************************
>         * Starting test for checking task  *
>         ************************************

DESCRIPTION
     >    void dump_status(string str, int val, bool debug)

> 	Dump is a tool to show strings in special frames. This causes clean view in the terminal. 
>         If debug = true - dump will be shown
>         if debug = false - dump will be hidden.
>         In addition, this dump shows a value in the frame. 
        

        
EXAMPLE 
       >  void ("number of fails:", 3, true)

>         ----------------------
>         |number of fails:  3 |
>         ----------------------

DESCRIPTION
  >      void dump_status(string str, bool status,bool debug)

> 	Dump is a tool to show strings in special frames. This causes clean view in the terminal. 
>         If debug = true - dump will be shown
>         if debug = false - dump will be hidden.
>         Status informs that the test is passed or failed. 

>        
>        * str is an error_code.
>         

        
EXAMPLE 
      >  dump_status(err, status, debug)

>        ------------------------------------------------
>        |FAIL: This task has not got: name of creator  |
>        ------------------------------------------------


DESCRIPTION
      >  enum code_err {
> 	    CREATOR_ERR  = 1,
> 	    DESC_ERR	 = 2,
> 	    ASSIGNE_ERR  = 3,
> 	    PRIORITY_ERR = 4,
> 	    ID_ERR       = 5,
> 	    CREATED_ERR  = 6,
> 	    UPDATED_ERR	 = 7,
>      };

> 	error_code returns a number which is caused by the switch and returns a correct error message.
>      
>      string err(int num_err)
> {
> 	string description;

> 	switch (num_err)
> 	{
> 	case 1:
> 		description = "This task has not got: name of creator";
> 		return description;
> 	case 2:
> 		description = "This task has not got: description!";
> 		return description;
> 	case 3:
> 		description = "This task has not got: assignee!";
> 		return description;
> 	case 4:
> 		description = "This task has not got: Priority!";
> 		return description;
> 	case 5:
> 		description = "This task has wrong ID - less than 0 or format is not correct, it should be INT";
> 		return description;
> 	case 6:
> 		description = "This task has wrong CREATED number - less than 0 or format is not correct, it should be 
>                 DOUBLE";
> 		return description;
> 	case 7:
> 		description = "This task has wrong UPDATED number - less than 0 or format is not correct, it should be 
>                 DOUBLE";
> 		return description;
> 	default:
> 		break;
> 	}
> }

        
EXAMPLE 
     >   dump_status(err, status, debug)

>        ------------------------------------------------
>        |FAIL: This task has not got: name of creator  |
>        ------------------------------------------------





