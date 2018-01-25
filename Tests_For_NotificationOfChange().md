# SYNOPSIS

#include "tests.h"

int Test1_For_Change(Task *task);

int Test2_For_Change(Task *task);

## DESCRIPTION

The Test1_For_Change and Test2_For_Change  functions tests whether class indicated by the argument 'task' contains correct required data. For example function Test1_For_Change check whether number of 'updated' is has a value less than 0 and if size of this variable is different from 4. If the condition is satisfied, the number 'numFail' increases, which determines whether errors occurred. Functions creates an output, which is a description of detected errors.

Required members:

		id : int

		reporter, description, assigne : string

		created, updated : double
### EXAMPLE
 if (task[j].id < 0 || sizeof(task[j].id) != 4)
		
   {
			
      error_code = ID_ERR;
			
      status = false;
			
      dump_status(err(error_code), status, debug);
			
      numFail++;
		
   }

### REFERENCES
Sacha K.: Inżynieria oprogramowania, Wydawnictwo Naukowe PWN, 2010

http://cpp0x.pl/artykuly/?id=67

https://brasil.cel.agh.edu.pl/~09sbfraczek/diagram-przypadkow-uzycia%2c1%2c9.html#

http://madeyski.e-informatyka.pl/download/MadeyskiOchodek14BookPLa.pdf

https://msdn.microsoft.com/pl-pl/library/hh598953.aspx