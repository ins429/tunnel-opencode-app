# Tunnel opencode React app

Reverse tunnel your local running app to a public address.
Then use ttyd (https://github.com/tsl0922/ttyd) to share the terminal running opencode.
Now enjoy your dynamic app from anywhere!


### start the app

```
npm run dev
```

### tunnel the local server running the app

```
cloudflared tunnel --url http://localhost:5173
```


### ttyd opencode terminal

```
ttyd --writable opencode

# with previous session
ttyd --writable opencode -s sis_3a9fe5e4affenFAG0u1kxFXkvV

# with basic auth
ttyd -c user:1234 --writable opencode -s sis_3a9fe5e4affenFAG0u1kxFXkvV
```

### tunnel the local server running the app

```
cloudflared tunnel --url http://localhost:7681
```

Now access the urls from tunnels for opencode and the app.


## Links

- https://github.com/tsl0922/ttyd
- https://github.com/anomalyco/opencode
- https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel
