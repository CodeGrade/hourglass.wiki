# Docker in production

Needed environment:
- `HOURGLASS_DATABASE_HOST` points to postgres server hostname/IP
- `SECRET_KEY_BASE`
- `RAILS_ENV`: `production`
- `BOTTLENOSE_URL`
- `BOTTLENOSE_APP_ID`
- `BOTTLENOSE_APP_SECRET`


# Test locally:
`docker run -p 3001:3001 -e HOURGLASS_DATABASE_HOST="postgres" -e RAILS_ENV="production" -e SECRET_KEY_BASE="aaaaaa" --name=hourglass -it hourglass:latest`