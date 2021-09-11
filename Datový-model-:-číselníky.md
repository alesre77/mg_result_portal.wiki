Popis datových struktur číselníků - dat které budou upravovány pouze přímým zásahem do dat tabulek, nebude dělán GUI.

## C_ROLE
Popis: číselník rolí uživatelů
|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ROLE       | STRING(5)        | Y        | kod aplikační role, primární klíč, unikátní záznam|
|ROLE_NAME  | STRING(30)       | Y        | název role|

Seznam rolí systému

|Attribute     | Datatype      | Mandatory|Description                                     |
|------------- |:-------------:|:--------:|:-----------------------------------------------|
|ROLE       | STRING(5)        | Y        | kod aplikační role, primární klíč, unikátní záznam|
|ROLE_NAME  | STRING(30)       | Y        | název role|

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

