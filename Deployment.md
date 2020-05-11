De site wordt gehost op secretariaat.ldpdonza.be.
Als webserver wordt nginx gebruikt, die de requests gaat door routen naar de Daphne service die de backend runt. 

Bij het deployen van de site moet er nog een webhook opgezet worden. Voorlopig is het:
- manueel pullen van de git
- requirements installeren (staan in `ldpdonza-management/requirements.txt`)
- migreren (`python3 manage.py migrate`)
- dan de Daphne-service herstarten (`sudo service daphne restart`)