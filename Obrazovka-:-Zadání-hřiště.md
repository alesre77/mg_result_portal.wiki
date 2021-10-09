Zadání hřiště turnaje (TOURNAMENT_COURSE)

Údaje jsou editovatelné pro přihlášené uživatele s rolí:

* Admin
* Pořadatel

![Zadani hriste](https://github.com/alesre77/mg_result_portal/blob/master/doc/images/zadani_hriste.png)

Název a typ hřiště jsou uloženy v tabulce TOURNAMENT_COURSE_HEADER:
ID - doplnění primárního klíče ze sequence SEQ_TOURNAMENT_COURSE_HEADER
NAME - jméno hřiště
COURSE_TYPE - výběr z číselníku C_COURSE_TYPE, není ukládáno u turnaje MČR pro KO systém


Jednotlivé dráhy jsou uloženy v tabulce TOURNAMENT_COURSE:
ID - doplnění primárního klíče ze sequence SEQ_TOURNAMENT_COURSE
TOURNAMENT_COURSE_HEADER_ID - vazba na hlavičku turnaje
NAME - jméno dráhy
ORDER - pořadové číslo dráhy
PAR - par dráhy, defaultně předvyplněno podle typu hřiště E-1, ostatní 2