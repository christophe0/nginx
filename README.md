# nginx.conf

> This config is not intended to be deployed as-is. It is a single-file reference that demonstrates
> a wide range of nginx features, tuning knobs, and hardening ideas in one place. Cherry-pick what
> applies to your environment and adapt paths, names, ciphers, and limits before using any part of
> it in production.

### Protocols & Transports

| Feature | Where |
|---|---|
| **IPv4 + IPv6** on the same listener | `listen [::]:443 ipv6only=off …` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen)|
| **HTTP/2 over TCP** | `http2 on;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_v2_module.html) |
| **HTTP/3 (QUIC / UDP)** | `listen [::]:443 quic;`, `quic_retry on;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_v3_module.html) |
| **Alt-Svc** so browsers discover HTTP/3 | `add_header Alt-Svc 'h3=":443"; ma=604800';` [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Alt-Svc)|
| **QUIC BPF** – kernel-level UDP socket demultiplexing | `quic_bpf on;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_v3_module.html#quic_bpf)|
| **QUIC GSO** – generic segmentation offload for UDP | `quic_gso on;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_v3_module.html#quic_gso)|
| **`reuseport`** – per-worker socket binding | on every `listen` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen)|
| **`deferred`** – `TCP_DEFER_ACCEPT` | reduces wakeups for empty/scan connections [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen)|

### TLS / Cryptography

| Feature | Where |
|---|---|
| **RSA + ECDSA certificates** | `ssl_certificate` / `ssl_certificate_key` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate)|
| **AES-GCM + ChaCha20-Poly1305** AEAD cipher suites | `ssl_ciphers …` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ciphers)|
| **Elliptic Curve + Post-Quantum key exchange** (ML-KEM + hybrid) | `ssl_ecdh_curve` `X25519MLKEM768`, `SecP256r1MLKEM768`, `MLKEM768`, `SecP384r1MLKEM1024`, `MLKEM1024`, `secp384r1` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ecdh_curve)|
| **Certificate compression** (zlib) | `ssl_certificate_compression on;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate_compression)|
| **Session cache, no tickets** | `ssl_session_cache shared:MozSSL:10m;` / `ssl_session_tickets off;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_session_cache)|
| **Reduced SSL buffer** to minimize TTFB | `ssl_buffer_size 4k;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_buffer_size)|

### Performance Tuning

| Feature | Where |
|---|---|
| Auto worker count + CPU affinity | `worker_processes auto;` / `worker_cpu_affinity auto;` [🔗 nginx](https://nginx.org/en/docs/ngx_core_module.html#worker_processes)|
| Increase connections per worker | `worker_connections 4000;` / `worker_rlimit_nofile 8192;` [🔗 nginx](https://nginx.org/en/docs/ngx_core_module.html#worker_connections)|
| Kernel sendfile + TCP_NODELAY batching | `sendfile on;` / `tcp_nopush on;` |
| PCRE JIT compilation | `pcre_jit on;` [🔗 nginx](https://nginx.org/en/docs/ngx_core_module.html#pcre_jit)|
| Reduced timer granularity | `timer_resolution 100ms;` [🔗 nginx](https://nginx.org/en/docs/ngx_core_module.html#timer_resolution)|
| Open-file descriptor cache | `open_file_cache max=256 inactive=2m;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html#open_file_cache)|
| Gzip (dynamic + static) with Vary header | `gzip on;` / `gzip_static on;` / `gzip_vary on;` [🔗 nginx](https://nginx.org/en/docs/http/ngx_http_gzip_module.html)|

### Rate Limiting

```nginx
limit_req_zone $binary_remote_addr zone=req:10m rate=20r/m;
limit_req      zone=req burst=100 nodelay;
limit_req_status 429;
```

* One shared zone keyed on the binary (packed) client IP.
* 20 req/min sustained, 100 burst, non-blocking.
* Rejected requests get **429** instead of the default 503.

### Rejecting Background Noise / Drive-by Scanners

* **Default server blocks** on :80 and :443 return **444** (connection closed, no response) and keep `access_log off` – so scanners that don't SNI match never leave a log line.
* **User-Agent map** (`$reject_ua`): drops empty, truncated, or malformed UA strings.
* **URI map** (`$reject_path`): drops double-slash paths and dot-directories (except `/.well-known/`).
* **Conditional access log** (`if=$do_log`): only requests that pass *both* checks are logged, cutting log volume.
* **`ignore_invalid_headers off`** malformed headers are rejected at parse time rather than passed through.

### HTTP Security Headers

All set in the HTTPS vhost via `add_header … always;` so they appear on 200, 301, 404, 429, etc.:

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | HSTS, 2-year max-age, subdomains, preload [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security) |
| `X-Content-Type-Options` | Mimetype sniffing protection [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)|
| `Content-Security-Policy` | Full policy incl. Sentry report-to, nonce-pinned scripts, `frame-ancestors 'none'`, `object-src 'none'`, etc. [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)|
| `Reporting-Endpoints` | Sentry security-reporting endpoint [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints)|
| `Referrer-Policy` | `strict-origin-when-cross-origin` [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy)|
| `Permissions-Policy` | Disables a long list of powerful APIs (camera, geolocation, USB, …) [🔗 mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy)|
| `Document-Policy` | `js-profiling` (Sentry) [🔗 wicg](https://wicg.github.io/document-policy/)|

Maps `$sec_exempt` / `$h_*` allow **per-path overrides** (`robots.txt`, `sitemap.xml`, `/.well-known/security.txt` don't get CSP / reporting headers).

## See also

A `HTTPS` resource record complements `Alt-Svc` advertising HTTP/3. [🔗 mdn](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS_RR)

```sh
$ dig HTTPS example.com
example.com.		300	IN	HTTPS	1 . alpn="h3,h2" ipv4hint=… ipv6hint=…
```

Use `CAA` to specify which CAs are allowed to issue certificates. [🔗 letsencrypt](https://letsencrypt.org/docs/caa/)
```sh
$ dig CAA example.com
example.com.		300	IN	CAA	0 issue "letsencrypt.org"
```

Validate your configuration using `s_client` [🔗 openssl](https://docs.openssl.org/3.5/man1/openssl-s_client/), `sslscan` [🔗 github](https://github.com/rbsec/sslscan), `testssl` [🔗 github](https://github.com/testssl/testssl.sh), or `http3` [🔗 github](https://github.com/currentspace/http3).

```
$ openssl s_client -quic -alpn h3 -x509_strict -verify_return_error -brief …:443 </dev/null
Connecting to …
CONNECTION ESTABLISHED
Protocol version: QUICv1
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=…
Hash used: SHA384
Signature type: ecdsa_secp384r1_sha384
Verification: OK
DONE
$ openssl s_client -alpn h2,http/1.1 -x509_strict -verify_return_error -brief …:443 </dev/null
Connecting to …
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=…
Hash used: SHA384
Signature type: ecdsa_secp384r1_sha384
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
DONE
```
```
$ sslscan …
Version: 2.1.5
OpenSSL 3.5.5 27 Jan 2026

Connected to …

Testing SSL server … on port 443 using SNI name …

  SSL/TLS Protocols:
SSLv2     disabled
SSLv3     disabled
TLSv1.0   disabled
TLSv1.1   disabled
TLSv1.2   enabled
TLSv1.3   enabled

  TLS Fallback SCSV:
Server supports TLS Fallback SCSV

  TLS renegotiation:
Session renegotiation not supported

  TLS Compression:
Compression disabled

  Heartbleed:
TLSv1.3 not vulnerable to heartbleed
TLSv1.2 not vulnerable to heartbleed

  Supported Server Cipher(s):
Preferred TLSv1.3  128 bits  TLS_AES_128_GCM_SHA256
Accepted  TLSv1.3  256 bits  TLS_AES_256_GCM_SHA384
Accepted  TLSv1.3  256 bits  TLS_CHACHA20_POLY1305_SHA256
Preferred TLSv1.2  256 bits  ECDHE-ECDSA-AES256-GCM-SHA384 Curve P-384 DHE 384
Accepted  TLSv1.2  256 bits  ECDHE-RSA-AES256-GCM-SHA384   Curve P-384 DHE 384
Accepted  TLSv1.2  256 bits  ECDHE-ECDSA-CHACHA20-POLY1305 Curve P-384 DHE 384
Accepted  TLSv1.2  256 bits  ECDHE-RSA-CHACHA20-POLY1305   Curve P-384 DHE 384
Accepted  TLSv1.2  128 bits  ECDHE-ECDSA-AES128-GCM-SHA256 Curve P-384 DHE 384
Accepted  TLSv1.2  128 bits  ECDHE-RSA-AES128-GCM-SHA256   Curve P-384 DHE 384

  Server Key Exchange Group(s):
TLSv1.3  192 bits  secp384r1 (NIST P-384)
TLSv1.3  260 bits  secp521r1 (NIST P-521)
TLSv1.2  192 bits  secp384r1 (NIST P-384)
TLSv1.2  260 bits  secp521r1 (NIST P-521)

  SSL Certificate:
Signature Algorithm: ecdsa-with-SHA384
ECC Curve Name:      secp384r1
ECC Key Strength:    192

Subject:  …
Altnames: DNS:…
Issuer:   YE2
```
```
$ http3 doctor https://… --chrome-profile …
PASS TCP reachability …: TCP connection reached the listener; TLS and certificate trust checked separately
PASS UDP/H3 reachability …: QUIC/H3 handshake reached the listener; this transport probe does not verify certificate trust
PASS System certificate trust (Node TLS): Node accepted the server chain using system roots; Chromium has additional local-CA rules for QUIC
PASS Verified H3 request: H3 request completed with certificate verification enabled
FAIL Alt-Svc over H2: Stream closed with error code NGHTTP2_PROTOCOL_ERROR
UNAVAILABLE curl --http3-only: Installed curl was built without HTTP/3
PASS Chrome alternative-service cache: No stored broken H3 alternative for this origin. A running browser may have newer in-memory state.
```
```
$ testssl --quiet …

 Further IP addresses:   ….
 rDNS (…):   …
 Service detected:       HTTP

 Testing protocols via sockets except NPN+ALPN

 SSLv2      not offered (OK)
 SSLv3      not offered (OK)
 TLS 1      not offered
 TLS 1.1    not offered
 TLS 1.2    offered (OK)
 TLS 1.3    offered (OK): final
 NPN/SPDY   not offered
 ALPN/HTTP2 h2, http/1.1 (offered)

 Testing cipher categories

 NULL ciphers (no encryption)                      not offered (OK)
 Anonymous NULL Ciphers (no authentication)        not offered (OK)
 Export ciphers (w/o ADH+NULL)                     not offered (OK)
 LOW: 64 Bit + DES, RC[2,4], MD5 (w/o export)      not offered (OK)
 Triple DES Ciphers / IDEA                         not offered
 Obsoleted CBC ciphers (AES, ARIA etc.)            not offered
 Strong encryption (AEAD ciphers) with no FS       not offered
 Forward Secrecy strong encryption (AEAD ciphers)  offered (OK)

 Testing server's cipher preferences

Hexcode  Cipher Suite Name (OpenSSL)       KeyExch.   Encryption  Bits     Cipher Suite Name (IANA/RFC)
-----------------------------------------------------------------------------------------------------------------------------
SSLv2
 -
SSLv3
 -
TLSv1
 -
TLSv1.1
 -
TLSv1.2 (no server order, thus listed by strength)
 xc030   ECDHE-RSA-AES256-GCM-SHA384       ECDH 384   AESGCM      256      TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
 xc02c   ECDHE-ECDSA-AES256-GCM-SHA384     ECDH 384   AESGCM      256      TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
 xcca9   ECDHE-ECDSA-CHACHA20-POLY1305     ECDH 384   ChaCha20    256      TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
 xcca8   ECDHE-RSA-CHACHA20-POLY1305       ECDH 384   ChaCha20    256      TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256
 xc02f   ECDHE-RSA-AES128-GCM-SHA256       ECDH 384   AESGCM      128      TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
 xc02b   ECDHE-ECDSA-AES128-GCM-SHA256     ECDH 384   AESGCM      128      TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
TLSv1.3 (no server order, thus listed by strength)
 x1302   TLS_AES_256_GCM_SHA384            ECDH/MLKEM AESGCM      256      TLS_AES_256_GCM_SHA384
 x1303   TLS_CHACHA20_POLY1305_SHA256      ECDH/MLKEM ChaCha20    256      TLS_CHACHA20_POLY1305_SHA256
 x1301   TLS_AES_128_GCM_SHA256            ECDH/MLKEM AESGCM      128      TLS_AES_128_GCM_SHA256

 Has server cipher order?     no
 (limited sense as client will pick)

 Testing robust forward secrecy (FS) -- omitting Null Authentication/Encryption, 3DES, RC4

 FS is offered (OK)           TLS_AES_256_GCM_SHA384 TLS_CHACHA20_POLY1305_SHA256 ECDHE-RSA-AES256-GCM-SHA384 ECDHE-ECDSA-AES256-GCM-SHA384 ECDHE-ECDSA-CHACHA20-POLY1305 ECDHE-RSA-CHACHA20-POLY1305 TLS_AES_128_GCM_SHA256 ECDHE-RSA-AES128-GCM-SHA256 ECDHE-ECDSA-AES128-GCM-SHA256
 KEMs offered                 MLKEM768 MLKEM1024 SecP256r1MLKEM768 X25519MLKEM768 SecP384r1MLKEM1024
 Elliptic curves offered:     secp384r1 secp521r1
 TLS 1.2 sig_algs offered:    RSA-PSS-RSAE+SHA512 RSA-PSS-RSAE+SHA384 RSA-PSS-RSAE+SHA256 RSA+SHA512 RSA+SHA384 RSA+SHA256 RSA+SHA224 ECDSA+SHA512 ECDSA+SHA384 ECDSA+SHA256 ECDSA+SHA224
 TLS 1.3 sig_algs offered:    ECDSA+SHA384 RSA-PSS-RSAE+SHA512 RSA-PSS-RSAE+SHA384 RSA-PSS-RSAE+SHA256

 Testing server defaults (Server Hello)

 TLS extensions (standard)    "server name/#0" "max fragment length/#1" "supported_groups/#10" "EC point formats/#11" "application layer protocol negotiation/#16" "extended master secret/#23" "compress_certificate/#27" "supported versions/#43" "key share/#51" "renegotiation info/#65281"
 Session Ticket RFC 5077 hint no -- no lifetime advertised
 SSL Session ID support       yes
 Session Resumption           Tickets no, ID: yes
 TLS clock skew               Random values, no fingerprinting possible
 Certificate Compression      0001/ZLIB 0003/Zstandard
 Client Authentication        none

  Server Certificate #1
   Signature Algorithm          SHA256 with RSA
   Server key size              RSA 3072 bits (exponent is 65537)
   Server key usage             Digital Signature, Key Encipherment
   Server extended key usage    TLS Web Server Authentication
   Serial                       … (OK: length 18)
   Fingerprints                 SHA1 …
                                SHA256 …
   Common Name (CN)             …  (request w/o SNI didn't succeed)
   subjectAltName (SAN)         …
   Trust (hostname)             Ok via SAN and CN (SNI mandatory)
   Chain of trust               Ok
   EV cert (experimental)       no
   Certificate Validity (UTC)   89 >= 30 days (…)
   ETS/"eTLS", visibility info  not present
   Certificate Revocation List  http://yr2.c.lencr.org/12.crl
   OCSP URI                     --
   OCSP stapling                not offered
   OCSP must staple extension   --
   DNS CAA RR (experimental)    available - please check for match with "Issuer" below: issue=letsencrypt.org
   Certificate Transparency     yes (certificate extension)
   Certificates provided        3
   Issuer                       YR2 (Let's Encrypt from US)
   Intermediate cert validity   #1: ok > 40 days (2028-09-02 23:59). YR2 <-- Root YR
                                #2: ok > 40 days (2032-09-02 23:59). Root YR <-- ISRG Root X1
   Intermediate Bad OCSP (exp.) Ok

  Server Certificate #2
   Signature Algorithm          ECDSA with SHA384
   Server key size              EC 384 bits (curve P-384)
   Server key usage             Digital Signature
   Server extended key usage    TLS Web Server Authentication
   Serial                       … (OK: length 18)
   Fingerprints                 SHA1 …
                                SHA256 …
   Common Name (CN)             …  (request w/o SNI didn't succeed, usual for EC certificates)
   subjectAltName (SAN)         …
   Trust (hostname)             Ok via SAN and CN (SNI mandatory)
   Chain of trust               Ok
   EV cert (experimental)       no
   Certificate Validity (UTC)   89 >= 30 days (…)
   ETS/"eTLS", visibility info  not present
   Certificate Revocation List  http://ye2.c.lencr.org/71.crl
   OCSP URI                     --
   OCSP stapling                not offered
   OCSP must staple extension   --
   DNS CAA RR (experimental)    available - please check for match with "Issuer" below: issue=letsencrypt.org
   Certificate Transparency     yes (certificate extension)
   Certificates provided        4
   Issuer                       YE2 (Let's Encrypt from US)
   Intermediate cert validity   #1: ok > 40 days (2028-09-02 23:59). YE2 <-- Root YE
                                #2: ok > 40 days (2032-09-02 23:59). Root YE <-- ISRG Root X2
                                #3: ok > 40 days (2032-09-02 23:59). ISRG Root X2 <-- ISRG Root X1
   Intermediate Bad OCSP (exp.) Ok


 Testing HTTP header response @ "/"

 HTTP Status Code             200 OK
 HTTP clock skew              0 sec from localtime
 Strict Transport Security    730 days=63072000 s, includeSubDomains, preload
 Public Key Pinning           --
 Server banner                nginx/1.31.10
 Application banner           --
 Cookie(s)                    (none issued at "/")
 Security headers             X-Content-Type-Options: nosniff
                              Content-Security-Policy: base-uri 'none'; default-src 'self'; img-src 'self' data:; style-src 'self' 'sha256-XXX'; style-src-elem 'unsafe-inline'; frame-ancestors 'none'; form-action 'self'; object-src 'none'; script-src 'self' 'sha256-XXX' https://js-de.sentry-cdn.com https://browser.sentry-cdn.com; connect-src https://oXXX.ingest.de.sentry.io https://browser.sentry-cdn.com; report-to default
                              Permissions-Policy: accelerometer=(),ambient-light-sensor=(),autoplay=(),battery-status=(),camera=(),display-capture=(),document-domain=(),encrypted-media=(),fullscreen=(),geolocation=(),gyroscope=(),magnetometer=(),midi=(),notification=(),payment=(),picture-in-picture=(),publickey-credentials-get=(),screen-wake-lock=(),spatial-tracking=(),storage-access=(),usb=(),web-share=(),xr-spatial-tracking=()
                              Referrer-Policy: strict-origin-when-cross-origin
 Reverse Proxy banner         --

 Testing vulnerabilities

 Heartbleed (CVE-2014-0160)                not vulnerable (OK), no heartbeat extension
 CCS (CVE-2014-0224)                       not vulnerable (OK)
 Ticketbleed (CVE-2016-9244), experiment.  not vulnerable (OK), no session ticket extension
 ROBOT                                     Server does not support any cipher suites that use RSA key transport
 Secure Renegotiation (RFC 5746)           supported (OK)
 Secure Client-Initiated Renegotiation     not vulnerable (OK)
 CRIME, TLS (CVE-2012-4929)                not vulnerable (OK)
 BREACH (CVE-2013-3587)                    potentially NOT ok, "gzip" HTTP compression detected. - only supplied "/" tested
                                           Can be ignored for static pages or if no secrets in the page
 POODLE, SSL (CVE-2014-3566)               not vulnerable (OK), no SSLv3 support
 TLS_FALLBACK_SCSV (RFC 7507)              No fallback possible (OK), no protocol below TLS 1.2 offered
 SWEET32 (CVE-2016-2183, CVE-2016-6329)    not vulnerable (OK)
 FREAK (CVE-2015-0204)                     not vulnerable (OK)
 DROWN (CVE-2016-0800, CVE-2016-0703)      not vulnerable on this host and port (OK)
                                           make sure you don't use this certificate elsewhere with SSLv2 enabled services, see  https://search.censys.io/search?resource=hosts&virtual_hosts=INCLUDE&q=…
 LOGJAM (CVE-2015-4000), experimental      not vulnerable (OK): no DH EXPORT ciphers, no DH key detected with <= TLS 1.2
 BEAST (CVE-2011-3389)                     not vulnerable (OK), no SSL3 or TLS1
 LUCKY13 (CVE-2013-0169), experimental     not vulnerable (OK)
 Winshock (CVE-2014-6321), experimental    not vulnerable (OK)
 RC4 (CVE-2013-2566, CVE-2015-2808)        no RC4 ciphers detected (OK)

 Running client simulations (HTTP) via sockets

 Browser                      Protocol  Cipher Suite Name (OpenSSL)       Forward Secrecy
------------------------------------------------------------------------------------------------
 Android 7.0 (native)         No connection
 Android 8.1 (native)         TLSv1.2   ECDHE-ECDSA-AES128-GCM-SHA256     384 bit ECDH (P-384)
 Android 9.0 (native)         TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Android 10.0 (native)        TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Android 11/12 (native)       TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Android 13/14 (native)       TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Android 15 (native)          TLSv1.3   TLS_AES_128_GCM_SHA256            X25519MLKEM768
 Chrome 101 (Win 10)          TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Chromium 137 (Win 11)        TLSv1.3   TLS_AES_128_GCM_SHA256            X25519MLKEM768
 Firefox 100 (Win 10)         TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Firefox 137 (Win 11)         TLSv1.3   TLS_AES_128_GCM_SHA256            X25519MLKEM768
 IE 8 Win 7                   No connection
 IE 11 Win 7                  TLSv1.2   ECDHE-ECDSA-AES256-GCM-SHA384     384 bit ECDH (P-384)
 IE 11 Win 8.1                TLSv1.2   ECDHE-ECDSA-AES256-GCM-SHA384     384 bit ECDH (P-384)
 IE 11 Win Phone 8.1          TLSv1.2   ECDHE-ECDSA-AES128-GCM-SHA256     384 bit ECDH (P-384)
 IE 11 Win 10                 TLSv1.2   ECDHE-ECDSA-AES256-GCM-SHA384     384 bit ECDH (P-384)
 Edge 15 Win 10               TLSv1.2   ECDHE-ECDSA-AES256-GCM-SHA384     384 bit ECDH (P-384)
 Edge 101 Win 10 21H2         TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Edge 133 Win 11 23H2         TLSv1.3   TLS_AES_128_GCM_SHA256            X25519MLKEM768
 Safari 18.4 (iOS 18.4)       TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Safari 15.4 (macOS 12.3.1)   TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Safari 18.4 (macOS 15.4)     TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Java 7u25                    No connection
 Java 8u442 (OpenJDK)         TLSv1.3   TLS_AES_256_GCM_SHA384            384 bit ECDH (P-384)
 Java 11.0.2 (OpenJDK)        TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 Java 17.0.3 (OpenJDK)        TLSv1.3   TLS_AES_256_GCM_SHA384            384 bit ECDH (P-384)
 Java 21.0.6 (OpenJDK)        TLSv1.3   TLS_AES_256_GCM_SHA384            384 bit ECDH (P-384)
 go 1.17.8                    TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)
 LibreSSL 3.3.6 (macOS)       TLSv1.3   TLS_CHACHA20_POLY1305_SHA256      384 bit ECDH (P-384)
 OpenSSL 1.0.2e               TLSv1.2   ECDHE-RSA-AES256-GCM-SHA384       521 bit ECDH (P-521)
 OpenSSL 1.1.1d (Debian)      TLSv1.3   TLS_AES_256_GCM_SHA384            521 bit ECDH (P-521)
 OpenSSL 3.0.15 (Debian)      TLSv1.3   TLS_AES_256_GCM_SHA384            521 bit ECDH (P-521)
 OpenSSL 3.5.0 (git)          TLSv1.3   TLS_AES_256_GCM_SHA384            X25519MLKEM768
 Apple Mail (16.0)            TLSv1.2   ECDHE-ECDSA-AES256-GCM-SHA384     384 bit ECDH (P-384)
 Thunderbird (91.9)           TLSv1.3   TLS_AES_128_GCM_SHA256            384 bit ECDH (P-384)

 Rating (experimental)

 Rating specs (not complete)  SSL Labs's 'SSL Server Rating Guide' (version 2009r from 2025-05-16)
 Specification documentation  https://github.com/ssllabs/research/wiki/SSL-Server-Rating-Guide
 Protocol Support (weighted)  100 (30)
 Key Exchange     (weighted)  90 (27)
 Cipher Strength  (weighted)  90 (36)
 Final Score                  93
 Overall Grade                A+
```
## Links

- https://ssllabs.com/ssltest/
- https://internet.nl/test-site/
- https://http3check.net/
- https://intodns.ai/tools/http3-checker
- https://securityheaders.com/
- https://validbot.com/
- https://immuniweb.com/ssl/
- https://secure-headers-project.owasp.org/
- https://hardenize.com/
- https://www.cisecurity.org/benchmark/nginx