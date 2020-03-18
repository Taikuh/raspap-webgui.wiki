## HTTP -> HTTPS

new files at
- `/etc/lighttpd/ssl/$HOSTNAME.local` (default)
- `/var/www/html/rootCA.pem` (fixed)

append to `/etc/lighttpd/lighttpd.conf`:

```
server.modules += ("mod_openssl")
$SERVER["socket"] == ":443" {
  ssl.engine = "enable"
  ssl.pemfile = "/etc/lighttpd/ssl/raspap.local.pem"
  ssl.ca-file = "/home/pi/.local/share/mkcert/rootCA.pem"
  server.name = "raspap.local"
  server.document-root = "/var/www/html"
}

$SERVER["socket"] == ":80" {
  $HTTP["host"] =~ "(.*)" {
    url.redirect = ( "^/(.*)" => "https://%1/$1" )
  }
}
```

# Make Lighttpd listen to only certain IPs

## HTTP & HTTPS

Append to `/etc/lighttpd/lighttpd.conf`

```
server.bind = "xxx.xxx.xxx.xxx"
```

## HTTPS

Change line to:

```
# $SERVER["socket"] == ":443" {
$SERVER["socket"] == "xxx.xxx.xxx.xxx:443" {
```