SYNOPSIS
 
	 #include "DeleteTask.h"
	

DESCRIPTION
      
          void DeleteTask(Task *task)

          DeleteTask is a notification function, which informs that the task is deleted. 
          In order to display notification, the test has to return value 0.
          The test checks all values in whole class variables. DeleteTask uses MessageBox to inform about the task.

         
EXAMPLE
 
         DeleteTask(task)



![example](https://zapodaj.net/293fa1806a91d.png.html)         





DESCRIPTION
      
          int test1_delete_task(Task *task,int num_case)
          int test2_delete_task(Task *task)

          test_delete_task is a function, which checks that the task is filled properly. 
          The test checks all values in whole class variables. The test returns an integer with a number of fails.

         This test checks list of tasks. Num case is a number of tasks in the list. If num_case = -1, test checks if 
         variable exists in class, num_case = 0 test works for single task, num_case > 0 test checks list of tasks.
         
EXAMPLE
 
         test1_delete_task(*&task,0);

SOURCES

       stackoverflow.com
       Symfonia c++, Jerzy Grębosz
       C++ Primer Plus (6th Edition) (Developer's Library)
       cplusplus.com
       experience gained in a job ( software validation ) 
       pasja-informatyki.pl
       https://docs.microsoft.com/pl-pl/visualstudio/test/writing-unit-tests-for-c-cpp
       https://msdn.microsoft.com/pl-pl/library/windows/desktop/ms645505(v=vs.85).aspx
       google.com ( :) ) 
       Lucjan Miękina INŻYNIERIA OPROGRAMOWANIA Wydawnictwa AGH, Kraków 2009, ISSN 0239-6114



