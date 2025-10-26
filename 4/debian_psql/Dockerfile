FROM debian:latest
RUN apt update -y && apt install -y postgresql-client
CMD ["bash", "-c", "psql -h $PGHOST -U $PGUSER -d $PGDATABASE -c 'SELECT NOW();'"]
