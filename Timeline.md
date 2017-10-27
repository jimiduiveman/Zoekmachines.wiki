**Toelichting**

Hoe en waarom?  

Bij het zoeken naar een term, wordt deze opgeslagen en vervolgens gebruikt als query tegen de database.
Er wordt gezocht binnen de vraag van alle moties, deze bevat meer informatie dan de titel.
Vervolgens wordt er met behulp van aggregations per jaartal het aantal hits per partij berekend.
Met behulp van html en css wordt deze informatie overzichtelijk weergegeven op een tijdlijn.

Plus en min punten?  

Door gebruik te maken van een verticale tijdlijn kan er overzichtelijk door de tijd heen gescrolld worden.
Echter kan men dan wel opmerken dat bepaalde jaartallen ontbreken in de dataset.
Daarnaast worden partijen als "Fractie Wilders" weergegeven als twee partijen, namelijk "Fractie" en "Wilders".  

**Code**  

       `            q = {

            "query": {
                "match": {
                    "vraag": search_query
                        }
                    },

      "size": 0,
      "aggs": {
        "prod_agg": {
          "terms": {
            "field": "jaar"
          },
          "aggs": {
            "brand_agg": {
              "terms": {
                "field": "partij"
              }
            }
          }
        }
      }
    }`