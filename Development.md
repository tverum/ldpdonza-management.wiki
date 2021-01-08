## Requirements

De volgende zaken zijn nodig voor development:
1. Een werkende installatie van python 3.6
2. Docker
3. Pip
4. MySQL
5. Een MySQL database genaamd 'ID309280_secretariaat' (hoofdlettergevoelig)
```bash
CREATE DATABASE 'ID309280_secretariaat';
```
6. Een Django user genaamd 'django' met als password 'django'
```bash
CREATE USER 'django'@'%' IDENTIFIED BY 'django';
GRANT ALL PRIVILEGES ON 'ID309280'.* TO 'django';
```

## Installeren van de requirements:

Voer het volgende commando uit in de project root
```bash
pip install -r ./requirements.txt
```

## Creëren van de databasestructuur

```bash
python manage.py migrate
```

## Opstarten van Redis channel
```bash
docker run -p 6379:6379 -d redis:5
```

## Opstarten van development server
```bash
python manage.py runserver
```

