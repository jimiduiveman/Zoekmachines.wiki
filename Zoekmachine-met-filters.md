**Toelichting**

Er kan binnen alle categorieën gezocht kan worden.  
Binnen de partijen, ministeries, jaartallen en de kamervraag.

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