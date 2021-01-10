De site wordt gehost op secretariaat.ldpdonza.be.
Als webserver wordt nginx gebruikt, die de requests gaat door routen naar de Daphne service die de backend runt. 

Bij het deployen van de site moet er nog een webhook opgezet worden. Voorlopig is het:
- manueel pullen van de git
- requirements installeren (staan in `ldpdonza-management/requirements.txt`)
- migreren (`python3 manage.py migrate`)
- statische files verzamelen in de static root
- dan de Daphne-service herstarten (`sudo supervisorctl restart all`)


Check ook dat het Redis-backend channel runt om de connectie met de websocket open te houden, via
`docker container ls`, daar zou een redis container moeten runnen.

Als dit niet het geval is, run `docker run -p 6379:6379 -d redis:5` om de container op te starten.