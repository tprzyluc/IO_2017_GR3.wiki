 AssignmentToTask()
## **Synopsis**

` #include "AssignmentToTask.h" `
        
        AssignmentToTask();
	AssignmentToTask(Zadanie noweZad);
	void Print();

	~AssignmentToTask();

## Description 

The AssignmentToTask class shows notification of assignment to task. 
This class display from class Zadanie 
     > - id task
>      - id owner
>      - id creator
>      - description
>      - priority

## Example 

![Example assignment task](https://zapodaj.net/images/1dc18d7e66ad9.jpg)

` string mess = "Task has been : ASSIGNED \n " + zadanie->owner + " assigned task nr " +to_string(zadanie->id_zadania)+" to " +zadanie->creator + "\n with description " + zadanie->opis + " with priority " + to_string(zadanie->priorytet);`
 `int msgboxID = MessageBox(NULL, mess.c_str(), NULL, MB_ICONEXCLAMATION | MB_OK);`
***
	

## References 
> [Lucjan Miękina INŻYNIERIA OPROGRAMOWANIA Wydawnictwa AGH, Kraków 2009, ISSN 0239-6114, s. 200-205](http://www.wydawnictwoagh.pl/INZYNIERIA-OPROGRAMOWANIA;s,karta,id,459)

> [Inżynieria oprogramowania Wydanie: Warszawa, 1, 2017 Seria / cykl: FUNDAMENTY INFORMATYKI Autor: Krzysztof Sacha Wydawca: Wydawnictwo Naukowe PWN strona 226-232](https://l.facebook.com/l.php?u=https%3A%2F%2Fksiegarnia.pwn.pl%2FInzynieria-oprogramowania%2C68447119%2Cp.html&h=ATOBziphGLz9sbjG39LjJQtVdY7CVCabyiyu4Bb_KiLRYE7occ5q4OubPaCoGn_b4nCeU6lIOmhxd_UettVOA6emoQ3jamXWcD7ULkakHIM3ZxTcnPWajpEzasj0AzQcnRqzd28ZeRLHhtc)









