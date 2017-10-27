**Toelichting**

Hoe en waarom?  

Bij het zoeken naar een term, wordt deze opgeslagen en vervolgens gebruikt als query tegen de database
Er wordt gezocht binnen de vraag van alle moties, deze bevat meer informatie dan de titel.
Vervolgens wordt er op basis van de moties die matchen gezocht naar "uncommonly common" woorden
Hier wordt een counter op losgelaten waarmee vervolgens de font-size bepaald wordt voor de WordCloud.

Plus en min punten?  

De resultaten zijn relevant voor de zoekterm en de woorden in de WordCloud geven een mooie representatie van de moties.
Door gebruik te maken van de "uncommonly common" woorden, is de relevantie van de woorden een pluspunt.
Dit houdt namelijk in dat de woorden in de WordCloud een hoge term frequency en een lage document frequency hebben.  

**Code**  

`  
    def gen_tags(words): # words is a dict with string:integer pairs
        return ' '.join([('<font size="%d">%s</font>'%(min(1+p*14/max(words.values()), 5), x)) for (x, p) in words.items()])

    def make_cloud(woorden):
        woorden = { k:woorden[k] for k in woorden if k not in search_query }
        cloud='<center>'+gen_tags(woorden)+'</center>'
        return cloud

    search_query = request.POST['wordcloud_search_box']
    # Do whatever you need with the word the user looked for
    q = {
            "query": {
                "match": {
                    "vraag": search_query
                }
            },
            "aggs" : {
                "tag" : {
                    "significant_terms" : {
                        "field": "vraag",
                        "size" : 30
                    }
                }
            },
            "size":0
        }`