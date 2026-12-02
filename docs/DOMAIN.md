# Putting the hub on a domain (HTTPS)

How to reach the Test Hub at `https://<your-domain>/` (and its demo at
`https://<your-domain>/demo/freight/`) instead of `http://<ip>:<port>/`. The
recipe is the one used to put this same hub on a real domain on an AWS EC2
instance in September 2026. It needs no load balancer. The certificate is
free, from Let's Encrypt; the domain costs about $11–15 a year.

```
browser --https--> <your-domain>:443   Caddy (certificate, auto-renew) --http--> 127.0.0.1:8880  the hub
browser --http---> <your-domain>:80    Caddy: redirect to https
```

**You need** a server that the internet can reach on ports 80 and 443
(a cloud VM with a public IP), with this repo set up on it
(`./testhub.sh setup`), and docker installed for Caddy. A laptop at home or
at the office usually isn't reachable from the internet, so for local use
stay on `http://127.0.0.1:8880/`.

## 1. The domain and its DNS

1. **Buy a domain** from any registrar (AWS Route 53, Cloudflare, …).
   - **Choose the ending with privacy in mind**: .us publishes the owner's
     contact details and allows no privacy protection; most others, like
     .com and .dev, allow it.
   - If the registrar sends a verification email, click it; unverified
     domains get suspended after about 15 days.
2. **Point it at the server** with two DNS A records (TTL 300):
   `<your-domain> → <server IP>` and `www.<your-domain> → <server IP>`.
3. **Check that the world sees it** before going further:
   `dig +short <your-domain> @8.8.8.8` must print the server's IP. A brand-new domain can sit on
   the registrar's *parking* nameservers for a while, even when the
   registrar's console shows yours. If the answer is some other IP, check
   the nameservers the registry has and set them to your DNS host's (see
   *Troubleshooting*).

## 2. Open ports 80 and 443

In the server's firewall or cloud security group, allow TCP **443** (HTTPS)
and **80** (for getting the certificate, and for redirecting `http://` to
`https://`). The hub's own port can stay closed: Caddy reaches the hub on
the machine itself.

## 3. Tell the hub its public address

Create `config.json` next to `testhub.sh`:

```json
{
  "site": {
    "host": "127.0.0.1",
    "port": 8880,
    "public_url": "https://<your-domain>",
    "behind_proxy": true
  }
}
```

Then run `./testhub.sh restart`.

- **`public_url` is required.** It is what lets buttons and forms (Run,
  Save, …) pass the hub's forged-request (CSRF) protection over HTTPS.
  Without it, pages load but every button fails with 403, and
  `./testhub.sh logs` says *"Origin checking failed"*. This was measured,
  not guessed.
- `behind_proxy` is meant to make the hub trust the proxy's headers, but
  currently has no effect. The hub's web server (waitress) drops those
  headers from proxies it wasn't told to trust. Set it anyway; a hub fix
  will make it count. Until then, a few links the hub builds itself (the
  demo's Developers page, its reset emails) say `http://`, and Caddy
  redirects them to `https://`.
- `"host": "127.0.0.1"` keeps the hub itself private: only Caddy, on the
  same machine, can reach it. Use `"0.0.0.0"` (and open the port) if you
  also want `http://<server IP>:8880/`.

## 4. Caddy: HTTPS and certificates

```bash
sudo mkdir -p /etc/caddy && sudo tee /etc/caddy/Caddyfile >/dev/null <<'EOF'
<your-domain> {
	encode gzip
	reverse_proxy 127.0.0.1:8880
}

www.<your-domain> {
	redir https://<your-domain>{uri} permanent
}
EOF
sudo docker run --rm -v /etc/caddy/Caddyfile:/etc/caddy/Caddyfile:ro,z caddy:2 \
    caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo docker run -d --name test-hub-caddy --restart unless-stopped --network host \
    -v /etc/caddy/Caddyfile:/etc/caddy/Caddyfile:ro,z \
    -v caddy_data:/data -v caddy_config:/config caddy:2
sudo docker logs test-hub-caddy 2>&1 | grep "certificate obtained successfully"
```

- **Start Caddy only after step 1's check passes.** Let's Encrypt checks
  the domain from several places; while DNS still differs somewhere, the
  first attempt fails. Caddy retries by itself, and the retry succeeded a
  minute later. Don't restart it in a loop: failures are rate-limited.
- **Keep the `caddy_data` volume.** The certificate lives there, and Caddy
  renews it by itself.
- `:z` is for SELinux (RHEL/Fedora); it's harmless elsewhere.

## 5. Verify

The three lines must print `200`, `200`, then `308` followed by the
`https://` address. (No `#` comments in this block on purpose: a Mac's zsh
would pass them to `curl` as extra addresses.)

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://<your-domain>/
curl -s -o /dev/null -w "%{http_code}\n" https://<your-domain>/demo/freight/
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" http://<your-domain>/
```

Then open `https://<your-domain>/tests/` in a browser and press **Run** on a
test. That is the check that proves `public_url` is right; a page load
doesn't.

## Keep in mind

- **The hub has no login by default.** On a public domain, anyone can run
  tests, and new domains get found within minutes (certificates are
  published in public logs). Set a shared password, `"password": "…"` in
  the `site` section of `config.json`. The demo pages under `/demo/` stay
  public by design.
- **Reboots.** Caddy comes back by itself. `./testhub.sh start` does not
  start itself after a reboot, so run it again, or set up a service. The
  main offline-deployment project ships the same hub as a system service,
  and as a docker image.
- **A changed server IP** (for example, a cloud instance stopped and
  started) needs the two DNS records updated.
- **A server stopped for a while:** delete the two DNS records until it is
  back. Its released IP goes to someone else, who would then receive
  your domain's visitors and could even get a certificate for it.
- **Starting it again** after a stop:
  1. Start the server and note its new IP.
  2. Point the two DNS records at that IP (step 1).
  3. Run `./testhub.sh start` (it does not start by itself).
  4. Run step 5's checks.

  Caddy comes back by itself, and renews the certificate when it needs
  to, once the records point at the server.

## Troubleshooting

| symptom | fix |
|---|---|
| pages load over https, but buttons fail with 403 | `public_url` is missing or wrong in `config.json`; `./testhub.sh restart` |
| the domain shows a parking page or a different IP | the registry still points at the registrar's parking nameservers: set your DNS host's nameservers at the registrar, then wait for cached answers to expire |
| Caddy logs `challenge failed … secondary validation` | DNS isn't the same everywhere yet; wait, and Caddy retries |
| `ERR_CONNECTION_REFUSED` on https | port 443 closed, or Caddy isn't running (`sudo docker ps`) |
| `502 Bad Gateway` | the hub isn't running: `./testhub.sh status`, `./testhub.sh start` |
