# Tesla Fleet public key host (GitHub Pages)

Serves the Tesla Fleet API public key for the Home Assistant integration at:

```
https://<your-pages-host>/.well-known/appspecific/com.tesla.3p.public-key.pem
```

## Deploy
1. Push this folder's contents to the **root** of a public GitHub repo.
   For a host-root URL, name the repo `<user>.github.io` (user/org site).
2. Repo → Settings → Pages → deploy from branch, root (`/`).
3. The empty `.nojekyll` file is **required** — without it GitHub's Jekyll
   build silently skips the `.well-known/` dotfolder.
4. Verify:
   `curl -i https://<user>.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem`

## The key file
`.well-known/appspecific/com.tesla.3p.public-key.pem` currently holds a
placeholder. Replace it with the exact PEM that Home Assistant shows during the
Tesla Fleet "Registering public key" step, then commit/push and confirm the
`curl` above returns it — **before** clicking Submit in Home Assistant (that
step triggers Tesla to fetch this file).

This is the **public** key only. The private key lives on Home Assistant at
`/config/tesla_fleet.key` and must never be hosted.
