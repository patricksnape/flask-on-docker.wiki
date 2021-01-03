# Services expected to be running
## The Let's Encrypt service
`docker-compose -f docker-compose.prod.yml up -d --build nginx-proxy-letsencrypt`
## Web Server
`docker-compose -f docker-compose.prod.yml up -d --build web`
# Uptime service
* https://uptimerobot.com/
  * Still passes if certificate is expired
# Database backup
```
DATE=`date +"%d_%b_%Y_%H%M"`
SQLFILE=/root/db-backups/${DATE}.sql
DATABASE=snapewedding_prod
USER=psnape

pg_dump -h localhost -U ${USER} ${DATABASE} | gzip > ${SQLFILE}.gz || exit 1
/root/snapewedding_venv/bin/aws s3 cp ${SQLFILE}.gz s3://snape-wedding/
find /root/db-backups -name '*.gz' -mtime +7 -exec rm {} \;
```