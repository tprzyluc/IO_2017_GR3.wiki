NotificationOfChange()


SYNOPSIS


#include "NotificationOfChange.h"

void change(Task *zadanie);


DESCRIPTION


To run function change(), must have been initialized NotificationOfChange object. Function initializes dialog box with notification of change in task and waits for user to close it. Displayed box contains:

   -assigned names,

   -description of task.

User can close notification with button.


EXAMPLE


...

Task task_new = new Task(id, user_id, reporter, description, assignee, created, updated);

NotificationOfChange *notify = new NotificationOfChange();

notify->change(task_new);

...


REFERENCES


Windows Dev Center:

  https://msdn.microsoft.com/pl-pl/library/windows/desktop/ms645505(v=vs.85).aspx

Inżynieria oprogramowania, Badania i praktyka, Redakcja naukowa, Lech Madeyski, Mirosław Ochodek, str: 40-44

  http://madeyski.e-informatyka.pl/download/MadeyskiOchodek14BookPLa.pdf

Activity diagram, State machine diagram

  https://brasil.cel.agh.edu.pl/~09sbfraczek/home%2c1%2c1.html