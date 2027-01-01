# ARMv7 HTTP interoperability

Follow the [cross-build setup](../armv7/README.md) through the external
HTTPS build to create the temporary webtest workspace. Keep the compiler,
wrapper and environment from that shell. Use a fresh webtest directory
for each run. The local checks require OpenSSL 3, Node.js and the ws package
(Ubuntu node-ws). They bind only to IPv4 loopback.

```sh
cd "$work/webtest"
cp -R "$repo/examples/armhttp" .
echo 'Workspace { members: ["std", "pkg/verify", "pkg/schedule", "pkg/html", "pkg/tls", "pkg/tls/io", "pkg/tls/awslc", "pkg/http", "pkg/http/client", "pkg/http/internal/test_support", "armhttps", "armhttp"] }' > workspace.blood
../blood-new build armhttp.main --target linux-armv7 -o ./http3
```

Create a disposable test CA and three leaves. Keep the keys in this temporary
directory. The client reads just the DER root. No system trust changes are
needed.

```sh
set -e
mkdir localcert
(
  cd localcert
  umask 077
  openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
    -keyout ca.key -out ca.pem -subj '/CN=Blood ARM test root' -days 3 \
    -addext 'basicConstraints=critical,CA:TRUE' -addext 'keyUsage=critical,keyCertSign,cRLSign'
  openssl x509 -in ca.pem -outform DER -out ca.der
  openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
    -keyout server.key -out server.csr -subj '/CN=arm-test'
  for name in good mismatch expired; do
    ip=127.0.0.1
    days=1
    if [ "$name" = mismatch ]; then ip=127.0.0.2; fi
    if [ "$name" = expired ]; then days=0; fi
    printf 'basicConstraints=critical,CA:FALSE\nsubjectAltName=IP:%s\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=serverAuth\n' "$ip" >leaf.ext
    openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
      -out "$name.pem" -days "$days" -extfile leaf.ext
  done
)
sleep 2
```

Run the server and client together. The expected exit code is zero. The last
two handshakes must fail with NameMismatch and Expired respectively. The server
can log TLS alerts for those requests.

```sh
(
  set -e
  NODE_PATH=/usr/share/nodejs node <<'NODE' &
const http = require("node:http")
const h2 = require("node:http2")
const fs = require("node:fs")
const { WebSocketServer } = require("ws")
const host = "127.0.0.1"
function serve(req, res) {
  console.log(req.httpVersion, req.url)
  res.writeHead(200, {"Content-Type": "text/plain"})
  res.end("arm-" + req.url.slice(1))
}
const ws = new WebSocketServer({host, port: 18713})
ws.on("connection", c => c.on("message", v => c.send(v.toString())))
http.createServer(serve).listen(18711, host)
h2.createServer({}, serve).listen(18712, host)
for (const [i, name] of ["good", "mismatch", "expired"].entries()) {
  const server = h2.createSecureServer({
    key: fs.readFileSync("localcert/server.key"),
    cert: fs.readFileSync("localcert/" + name + ".pem"),
    minVersion: "TLSv1.3"
  }, serve)
  server.on("tlsClientError", e => console.log(name, e.code))
  server.listen(18714 + i, host)
}
NODE
  server=$!
  trap 'kill "$server" 2>/dev/null || true' EXIT
  sleep 1
  kill -0 "$server"
  BLOOD_THREADS=4 BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 timeout 32s \
    qemu-arm -cpu cortex-a7 -L "$ARM_ROOT/usr/arm-linux-gnueabihf" ./http3
)
```

This exercises HTTP/1.1, cleartext HTTP/2, WebSocket echo and HTTP/2 over
TLS 1.3. The client uses tls.awslc.Live with the [armhf build of AWS-LC](../../pkg/tls/awslc/armv7.md).
