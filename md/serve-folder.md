@http
@network
@sharing
@recipes

# Serve a local folder over LAN

## Find your IP

    ip -4 -br addr show       # e.g. 192.168.1.20 on wlp*
    ip -6 -br addr show wlp192s0

## Python (built-in)

    python3 -m http.server 8000 --bind 0.0.0.0 --directory /path   # IPv4
    python3 -m http.server 8000 --bind :: --directory /path        # IPv6 + IPv4 (dual-stack)

Peer opens:

    http://192.168.1.20:8000
    http://[2a02:...:dcf9]:8000     # IPv6 needs brackets

- `::` serves IPv4 too if `net.ipv6.bindv6only = 0` (default).
- Global IPv6 (`2a02:...`) may be reachable from the internet if the router's IPv6 firewall allows it.
- `fe80::` link-local: needs a zone id, poorly supported by browsers; skip.
- Firewall: `sudo ufw allow 8000/tcp`.
- Plain HTTP, no auth: anyone on the network can read it.

## miniserve (recommended, `apt install miniserve`)

Dual-stack by default, nice UI.

    miniserve -p 8000 -q /path                 # -q: print QR code
    miniserve -p 8000 -u -z /path              # -u: upload, -z: download folder as zip
    miniserve -p 8000 --auth user:pass /path

## Alternatives

    caddy file-server --browse --listen :8000 --root /path   # apt install caddy
    webfsd -F -p 8000 -r /path                               # apt install webfs
    busybox httpd -f -p 8000 -h /path                        # apt install busybox
    dufs -A -p 8000 /path                                    # cargo install dufs (upload/delete/search)
    npx serve -l 8000 /path                                  # node
