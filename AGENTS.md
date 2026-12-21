# AGENTS.md — 2usbc/pay-2usbc-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-2usbc-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/2usbc.com/pay-2usbc-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
