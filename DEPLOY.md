# drillo.pro — publikacja (GitHub + Cloudflare)

Kod jest w prywatnym repozytorium GitHub. Cloudflare po każdym wypchnięciu zmian na `main` sam publikuje stronę na drillo.pro.

## Jednorazowo: Cloudflare (Workers, pliki statyczne)

1. Cloudflare → **Workers & Pages → Create → Import a repository** → `phz7/drillo`.
2. Project name: `drillo` (musi się zgadzać z `name` w `wrangler.jsonc`).
   Build command: puste · Deploy command: `npx wrangler deploy` (domyślne).
3. **Deploy** — strona działa pod `drillo.<konto>.workers.dev`.
4. Worker `drillo` → **Settings → Domains & Routes → Add → Custom domain**: `drillo.pro`, potem `www.drillo.pro`. DNS i HTTPS ustawiają się same.

## Na co dzień

- Zmiana w repozytorium (gałąź `main`) → Cloudflare publikuje automatycznie, zwykle w minutę.
- Wszystko, co trafia na stronę, leży w `public/` (`index.html`, tła `bg/`, ikony, `_headers`).

## Lokalnie

```
cd public && python3 -m http.server 8000   # podgląd: http://localhost:8000
```
