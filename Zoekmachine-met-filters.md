**Toelichting**

Er kan binnen alle categorieën gezocht kan worden.  
Binnen de partijen, ministeries, jaartallen en de kamervraag.

Hoe en waarom?

Bij het zoeken naar termen, worden deze opgeslagen en vervolgens gebruikt als query tegen de database Er wordt gezocht binnen de vraag, de partij en het jaar van alle moties. Hierbij wordt een zo hoog mogelijke score gezocht voor alle drie de categoriën. Tevens kan er ook gezocht worden op een of twee categoriën.

Plus en min punten?

De resultaten zijn relevant voor de zoekterm en de titel weergeeft de inhoud van de motie correct. Hierbij wordt bovendien goed rekening gehouden met het voorkomen van de gegeven zoektermen. Bijvoorbeeld wanneer er maar twee termen gematcht worden scoort dit document beduidend lager dan bij drie gematchte termen. Een enkel minpunt is dat wanneer er maar een van de drie gegeven termen matcht, de resultaten minder relevant zijn voor de query.

**Code**  

    q = {
      "query": {
        "bool": {
          "should": [
            { "match": { "vraag":  faceted_search_query }},
            { "match": { "jaar": jaar1_search_query   }},
            { "match": { "partij": partij1_search_query   }},
            { "match": { "ministerie": ministerie1_search_query   }}
          ]
        }
      },
      "highlight": {
          "fields" : {
              "titel" : {}
          }
      }
    }