**Toelichting**

Hoe en waarom?  

Bij het zoeken naar een term, wordt deze opgeslagen en vervolgens gebruikt als query tegen de database
Er wordt gezocht binnen de vraag van alle moties, deze bevat meer informatie dan de titel.
Hierdoor zijn er resultaten zichtbaar waarbij de zoekterm(en) niet gehighlight is, maar de resultaten wel relevant zijn.

Plus en min punten?  

De resultaten zijn relevant voor de zoekterm en de titel weergeeft de inhoud van de motie correct.
Echter wanneer er gezocht wordt op de Nederlandse term "file", worden moties met het Engelse "file" ook weergeven.  

**Code**  
`q = {`
        `"query" : {`
            `"match" : {`
                `"vraag" : search_query`
            `}`
        `},`
        `"highlight": {`
            `"fields" : {`
                `"titel" : {}`
            `}`
        `}`
    `}`