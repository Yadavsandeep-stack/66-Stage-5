FROM mitmproxy/mitmproxy:latest

WORKDIR /app

ENTRYPOINT mitmdump --mode reverse:http://${SERVER_HOSTNAME}:${SERVER_PORT} -p 8002 --set block_global=false --no-http2
