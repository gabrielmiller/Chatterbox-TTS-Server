# TLS renewal

Plant this script, fill in the variables, make it executable, and run it. If you're using a different dns provider than cloudflare, alter it as needed.

```sh
#!/bin/bash

EMAIL=""
DOMAIN=""

sudo -E certbot certonly -d "$DOMAIN" --email "$EMAIL" --dns-cloudflare --agree-tos --preferred-challenges dns --non-interactive --dns-cloudflare-credentials cloudflare.ini --dns-cloudflare-propagation-seconds 30
```
