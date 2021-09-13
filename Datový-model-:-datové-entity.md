Datový model - uživatelská data zadávána přes aplikaci,

## PLAYER
Popis: evidence celkové databáze hráčů. 

|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID            | NUMBER        | Y        | primární klíč, unikátní identifikátor záznamu, doplňuje se automaticky ze sequence SEQ_PLAYER|
|REG_NR        | NUMBER        | Y        | registrační číslo, unikátní v kombinaci s REG_STATE - UK_01_PLAYER 
|REG_STATE     | STRING(5)     | Y        | stát registrace, defaultně CZ, pro "registraci" cizinců možnost D/A/PL/SK atd. Společný unikátní klíč UK_01_PLAYER|
|LAST_NAME| STRING(50)|Y| Příjmení hráče|
|FIRST_NAME| STRING(50)|Y| Křestní jméno|
|BIRTH_YEAR|NUMBER|N|Rok narození, neveřejná informace, používá se pro procesy na pozadí k určení aktuální kategorie|
|CLUB|NUMBER|Y|Mateřský klub hráče, reference do číselníku C_CLUB, FK_01_PLAYER|
|CLUB_HOST|NUMBER|N|Klub hostování, reference do číselníku C_CLUB, FK_02_PLAYER|
|ACTIVE_REG|STRING(1)|Y|Příznak Y/N, zda má hráč zaplacenou registraci ČMGS a je následně počítán do bodování turnaje apod.|
|VT|STRING(1)|N|Výkonnostní třída platná pro aktuální rok, update se provádí ručně na začátku roku|

***

## USER
Popis: evidence uživatelů systému 
|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID            | NUMBER        | Y        | primární klíč, unikátní identifikátor záznamu|
|USERNAME      | STRING(30)    | Y        | uživatelské jméno|
|PWD           | STRING(255)   | Y        | heslo, hashované|
|ROLE          | STRING(5)     | Y        | uživatelská role|
|LAST_NAME| STRING(50)|Y| Příjmení uživatele|
|FIRST_NAME| STRING(50)|Y| Křestní uživatele|
|PLAYER_ID| NUMBER|N| Vazba na registrovaného hráče|

***

## TOURNAMENT
Popis: evidence turnajů 
|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID            | NUMBER        | Y        | primární klíč, unikátní identifikátor záznamu|
|NAME      | STRING(255)    | Y        | název turnaje|
|TOUR_TYPE_ID  | NUMBER   | Y        | typ turnaje, odkaz do číselníku typů turnaje - C_TOURNAMENT_TYPE|
|DIRECTOR| STRING(50)|N| Příjmení a jméno ředitele turnaje|
|HEAD_REFEREE| STRING(50)|N| Příjmení a jméno hlavního rozhodčího|
|REFEREE| STRING(255)|N| Příjmení a jméno rozhodčích|
|JURY| STRING(255)|N| Příjmení a jméno členů jury|

***

## TOURNAMENT_COURSE
Popis: evidence hřišť(e) turnaje, vyjmenované dráhy 
|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID            | NUMBER        | Y        | primární klíč, unikátní identifikátor záznamu|
|TOURNAMENT_ID | NUMBER        | Y        | odkaz na turnaj, jehož součástí je hřiště |
|COURSE_TYPE_ID| NUMBER        | Y        | typ hřiště, odkaz do číselníku typů turnaje - C_COURSE_TYPE|

|LAST_NAME| STRING(50)|Y| Příjmení uživatele|
|FIRST_NAME| STRING(50)|Y| Křestní uživatele|
|PLAYER_ID| NUMBER|N| Vazba na registrovaného hráče|