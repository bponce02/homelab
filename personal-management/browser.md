# Agent browser

The browser is a persistent Neko Chromium desktop, shared by all chats. The app
connects with Stagehand at `http://browser:9223` over `browser-control`.
`browser-cdp` proxies that private port to Chromium's loopback DevTools port.
Neither DevTools port is published on the host. Do not expose them publicly:
DevTools grants control of the browser and its saved logins.

The viewer is http://100.126.9.60:8095 on Tailscale. Its HTTP port and WebRTC UDP
ports 52000–52100 bind only to the Tailscale address. Use any display name and the
admin password to take control. Retrieve the password on the homelab with:

```sh
sudo grep '^NEKO_MEMBER_MULTIUSER_ADMIN_PASSWORD=' /etc/dokploy/personal-management-browser/viewer.env
```

That root-only file also sets `NEKO_MEMBER_MULTIUSER_USER_PASSWORD`. It is outside
the checkout so deployments do not overwrite it, and inside `/etc/dokploy` so
Dokploy can read it. Never commit it. Keep a secure backup separately.

`browser-profile` preserves browser tabs and logins across container restarts.
`browser-extension` copies the app image's Stagehand helper into a shared volume
before the browser starts, mounted at the same absolute path Stagehand uses.
The init service has no network access. The browser does not mount app data,
provider credentials, or the Docker socket.

Sign in and solve CAPTCHAs yourself in the viewer. The browser is shared, not an
isolated session per chat. Sandbox reset does not reset this browser.
