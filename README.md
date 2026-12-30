Deploy a nginx server with ssl and brotli with docker

# setup
1. rename/edit `nginx/conf.d/example.conf` to add your website
2. `./deploy.sh`
3. get the certificate
4. uncomment the ssl config from your site .conf file
5. reload nginx

# commands

reload nginx
`sudo docker compose exec webserver nginx -s reload`

get certificate
`sudo docker compose run --rm --entrypoint "" certbot certbot certonly --webroot --webroot-path /var/www/certbot/ -d example.org`

renew certificate
`sudo docker compose run --rm --entrypoint "" certbot certbot renew`

delete certificate (remove the ssl config from your site .conf file first)
`sudo docker compose run --rm --entrypoint "" certbot certbot delete --cert-name example.org`

# maintenance mode

Sites that include `maintenance.conf` answer every request with `sites/_errors/maintenance.html` (503) while their flag file exists. It takes effect immediately, without reloading nginx. Webhooks and API calls are blocked too. The file name is the first `server_name` of the site.

run these on the server, in the nginx folder

on
`touch sites/_maintenance/example.org`

off
`rm sites/_maintenance/example.org`

# cloud provider blocking

Sites that include `block-clouds.conf` drop requests from cloud providers. The `cloud-ips` container refreshes the ranges every day. Add your own exceptions to `nginx/snippets/cloud-allow.conf`.

refresh the ranges now (wait for `Wrote ... blocked ranges` in the logs, then reload nginx)
`sudo docker compose restart cloud-ips`
`sudo docker compose logs cloud-ips`
