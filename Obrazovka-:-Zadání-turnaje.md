Zadání nového turnaje (TOURNAMENT)

Údaje jsou editovatelné pro přihlášené uživatele s rolí:

* Admin
* Pořadatel
* Schvalovatel - pouze schválení turnaje

Zadání nového turnaje
![Zadani turnaje](https://github.com/alesre77/mg_result_portal/blob/master/doc/images/zalozeni_turnaje.png)

Zadávané položky:
* Název turnaje (TOURNAMENT.NAME) - povinné pole
* Datum (TOURNAMENT.DATE) - povinné pole
* Datum do (TOURNAMENT.DATE_TO) - nepovinné pole, k vyplnění pro více denní turnaje
* Pořadatel (TOURNAMENT.ORGANIZER) - povinné pole, výběr ze seznamu klubů, pokud není možné vybrat je možné vybrat "Jiný" a zadat do textového pole
* Kategorie turnaje (TOURNAMENT.TOUR_CATEGORY_ID) - povinné pole, výběr ze seznamu číselníku [C_TOURNAMENT_CATEGORY](https://github.com/alesre77/mg_result_portal/wiki/Datov%C3%BD-model-:-%C4%8D%C3%ADseln%C3%ADky#c_tournament_category)
* Země/oblast (TOURNAMENT.REGION) - povinné pole, určení regionu pro který se turnaj koná - oblasti/země/republika [C_REGION](https://github.com/alesre77/mg_result_portal/wiki/Datov%C3%BD-model-:-%C4%8D%C3%ADseln%C3%ADky#c_region)
* Pořadí turnaje (TOURNAMENT.TOUR_ORDER) - nepovinné pole, pro turnaje type OPEN, TOUR, GRAND PRIX důležité pro výpočet žebříčku
* Ředitel (TOURNAMENT.DIRECTOR) - povinné pole
* Vrchní rozhodčí (TOURNAMENT.HEAD_REFEREE) - povinné pole
* Rozhodčí (TOURNAMENT.REFEREE) - nepovinné pole
* Jury (TOURNAMENT.JURY) - nepovinné pole, při read-only pohledu na turnaj je v této položce součet hodnot Ředitel+Vrchní rozhodčí+Jury
* Typ turnaje (TOUR_PLAY_TYPE) - povinné pole, pro turnaje ČMGS krom MČR se jedná o turnaje "na rány", bude předvyplněno a nebude možné měnit. Pro MČR jsou předvybrané oba typy bez možnosti změny. Pro klubový turnaj bude možné vybrat alespoň jednu z obou možností. pokud budou vybrány obě možnosti, je turnaj na rány kvalifikací pro KO. technický detail: pro vybraný typ turnaje vzniká záznam v tabulce TOUR_PLAY_TYPE
* Týmové soutěže - nepovinné. Pomocí tlačítka Upravit je možné přidat týmové soutěže - jméno, týmy, způsob hodnocení
* Účastníci - tlačítko pro přehled účastníků turnaje (hráčů), zařazení do kategorií, rozlosování apod.

z obrazovky je možné přejít na zadání hřiště, pro turnaj kategorie MČR jsou zadávána 2 hřiště, povinně. pro ostatní turnaje se zadává pouze jedno hřiště, v tom případě bude zobrazeno pouze jedno tlačítko, bez označení pořadí hřiště. Otevírá se obrazovka: [Zadání hřiště](https://github.com/alesre77/mg_result_portal/wiki/Obrazovka-:-Zad%C3%A1n%C3%AD-h%C5%99i%C5%A1t%C4%9B)

Pro uživatele s rolí Schvalovatel je přístupné tlačítko "Schválení", které umožní turnaj započítat do ČMGS žebříčků dle definovaných pravidel. Po schválení turnaje není možná editace žádné uživatelské roli.