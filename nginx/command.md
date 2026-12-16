```bash
# a command start
docker compose up -d
# check the conf
docker exec nginx-proxy nginx -t
# reload nginx server
docker exec nginx-proxy nginx -s reload
```