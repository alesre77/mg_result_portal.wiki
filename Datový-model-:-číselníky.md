Popis datových struktur číselníků - dat které budou upravovány pouze přímým zásahem do dat tabulek, nebude dělán GUI.

## C_ROLE
Popis: číselník rolí uživatelů
|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ROLE       | STRING(10)        | Y        | kod aplikační role, primární klíč, unikátní záznam|
|ROLE_NAME  | STRING(30)       | Y        | název role|
|ROLE_REGION | STRING(5)       | N        | pro schvalovatele výsledovek platí rozsah dle regionu, viz číselník C_REGION |

Seznam rolí systému

|Role     | Description      |
|------------- |:-------------|
|ADMIN     | Správce systému, přístup ke všem funkčnostem       |
|STK  | Schvalovatel - schvalování výsledkových listin dle regionu - CZ/CS/MJ/MS/C/M       |

***

## C_REGION
Popis: číselník oblastí/zemí
|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|REGION       | STRING(2)        | Y        | kod oblasti, primární klíč, unikátní záznam|
|REGION_NAME  | STRING(30)       | Y        | název oblasti|
|STATE       | STRING(1)        | Y        | kod země|
|STATE_NAME  | STRING(30)       | Y        | název země|

***


## C_CLUB
Popis: číselník klubů pro potřeby registrace hráčů

|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID            | NUMBER        | Y        | primární klíč, unikátní identifikátor záznamu|
|NAME        | STRING(500)        | Y        | Oficiální název klubu|
|NAME_SHORT | STRING(50)|Y| Zkrácený název pro potřeby výsledovky|
|REGION|STRING(2)|Y|Kod oblasti |

***


## C_COURSE_TYPE
Popis: číselník typů povrchu

|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|CODE          | STRING(5)        | Y        | kod povrchu, primární klíč, unikátní identifikátor záznamu|
|NAME        | STRING(20)        | Y        | Název povrchu|

Seznam povrchů

|Role     | Description      |
|------------- |:-------------|
|E     | Eternit       |
|B  | Beton|
|F|Filc|
|MOS|Adventure|

***


## C_TOURNAMENT_CATEGORY
Popis: číselník kategorie turnajů

|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID          | NUMEBR        | Y        | primární klíč, unikátní identifikátor záznamu|
|CODE        | STRING(5)        | Y        | kod kategorie turnaje|
|NAME        | STRING(50)        | Y        | název kategorie turnaje|

Seznam kategorií turnaje

|ID     | CODE      |NAME |
|------------- |:-------------|:-------------|
|1     | OPEN       | Open |
|2     | KP       | Krajský přebor |
|3     | T       | Tour |
|4     | PZ       | Přebor země |
|5     | GP       | Grand Prix |
|6     | MCR       | Mistrovství ČR |
|7     | JT       | Junior Trophy |
|8     | KT       | Klubový turnaj |

***

## C_TOURNAMENT_TYPE
Popis: číselník typu turnajů - z pohledu způsobu vyhodnocování turnaje, 

|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ID          | NUMEBR          | Y        | primární klíč, unikátní identifikátor záznamu.|
|NAME        | STRING(50)      | Y        | název typu turnaje|

Seznam kategorií turnaje

|ID     |NAME |
|------------- |:-------------|
|1     | na rány     | 
|2     | na jamky    |