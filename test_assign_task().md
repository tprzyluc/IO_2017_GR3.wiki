test1_assign_task() / test2_assign_task()

## SYNOPSIS

`#include "AssignmentToTask"`

`int test1_assign_task(Zadanie* zadanie)`

`int test2_assign_task(Zadanie* zadanie)`

## DESCRIPTION


Functions: test1_assign_task() and test2_assign_task() are in the Tests.h class.
The tests verify the correctness of the class's operation - its functionality. All attributes of the class AssignmentToTask.h that refer to the notification are covered by the tests.


Tests are performed for:
- int id_task;
- string id_owner;
- string id_creator;
- string description;
- int priority;`

## EXAMPLE

Example checking variable: int id_zadanie

if (zadanie->id_zadania < 0)

{

    error_code = ID_ERR;
    status = false;
    dump_status(err(error_code), status, debug);
    bledy++;
}



## REFERENCES

http://madeyski.e-informatyka.pl/download/MadeyskiOchodek14BookPLa.pdf

"Inżynieria oprogramowania, Badania i praktyka";Lech Madejski, Mirosław Ochodek; rozdział VIII str 157, Wydawnictwo NAKOM, ISBN 978-83-63919-15-3

https://msdn.microsoft.com/pl-pl/library/hh598953.aspx

Dokumentacja produktów Microsoft, Testy jednostkowe dla C/C++ w Visual Studio

