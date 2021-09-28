Zadání nového turnaje (TOURNAMENT)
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
* Jury (OURNAMENT.JURY) - nepovinné pole, při read-only pohledu na turnaj je v této položce součet hodnot Ředitel+Vrchní rozhodčí+Jury