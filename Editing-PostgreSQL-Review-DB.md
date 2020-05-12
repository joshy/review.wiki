## DB Password
DB password can be found on the server in the `instance/config.cfg` file.

### Backup from Snowfox
Backup location on  Snowfox `/mnt/4t/review_backup/`
```
pg_dump --user review --host localhost --no-owner -d review -F c  -t reports > 2017-12-11-review.db
```

### Import from Backup to local machine
```
pg_restore --dbname=review 2017-12-11-review.db --user review --password -h 127.0.0.1 --clean
``` 

### To update the calculations on the database run
```
python3 -c 'from runpolling import calculate_comparison; calculate_comparison()'
```

### To connect via psql
```
psql -h localhost -p 5432 -U review
```

### To run a sql script 
psql -U review -h localhost -d review -a -f <script-name>.sql