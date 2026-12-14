# exampler-voltsite-api

> **Nagłówek**
> - `/srv/src/voltcraft/examplers/cleancode-exampler.md`: zasady kodu (wymagany)
> - `/srv/src/voltcraft/examplers/default-exampler.md`: wzór examplera (wymagany)
> - `/srv/src/voltcraft/examplers/exampler-voltsdk-api.md`: biblioteka `voltapi-sdk` (połączenie z bazą, klucze Discorda botów)
> - `/srv/src/voltcraft/examplers/exampler-voltgateway.md`: przez to idą wszystkie dane (klient `site-api`)
> - `/srv/src/voltcraft/examplers/exampler-volteconomy.md`: źródło `VoltEconomy` (monety, XP, poziomy) czytanych przez API
> - `/srv/src/voltcraft/examplers/exampler-voltranks.md`: `VoltRanks`, `Config/VoltRanks.ranks`
> - `/srv/src/voltcraft/examplers/exampler-voltclans.md`: klany (`Clans`, `VoltClans`)
> - `/srv/src/voltcraft/examplers/exampler-voltbedwars.md`: `Stats.BedWars`, `Stats.AllWins/AllLosses`
> - `/srv/src/voltcraft/examplers/exampler-volthub.md`: `Config/VoltHUB.stats-seasons`
> - `/srv/src/voltcraft/examplers/exampler-voltvelocity.md`: proxy: `Accounts` (`PlayTime`, `Ips`, `Recover.DiscordId`), `Instances` (`Online`)
> - `/srv/src/voltcraft/node/voltsite-api/index.js`: cały kod API (jeden plik)
> - `/srv/src/voltcraft/node/voltsite-api/.env.example`: wzór `.env` (bez sekretów)
> - `/var/lib/voltos/volumes/srr3wqupwm2o/` (node1): wdrożenie (kontener `voltos-srr3wqupwm2o`)
> - `/var/lib/voltos/volumes/srr3wqupwm2o/gateway.json` (node1, sekret): dostęp do bramy (`GATEWAY_FILE`)
> - `/srv/src/voltcraft/site/`: strony (Next.js) wołające to API

## Nazwa projektu
VoltSite-API (usługa Node.js: REST API strony VoltCraft)

## Krótki opis
Wewnętrzne REST API, przez które strony sieci (strona główna, rekrutacje, panel treści, VoltOS) czytają dane z bazy: statystyki graczy, topki, klany, liczbę graczy online. Obsługuje też zapisy strony: podania rekrutacyjne, treści z panelu, odwiedziny, logowanie przez Discord i zamówienia ze sklepu.

## Długi opis

### Wersja
`version` w `package.json`: **1.0.1** (na node1 `package.json` ma jeszcze 1.0.0, kod `index.js` identyczny z node2). Opisany stan: 1.0.1 (2026-12-13).

### Uruchomienie i wdrożenie
- Wdrożone na **node1**: wolumin `/var/lib/voltos/volumes/srr3wqupwm2o`, kontener `voltos-srr3wqupwm2o` (`node:20-bookworm-slim`), komenda `node index.js`, port `3300` opublikowany tylko na `127.0.0.1` hosta. W środowisku kontenera: `HOST=0.0.0.0`, `PORT`, `TRUSTED_PROXIES` (brama sieci Dockera), `GATEWAY_FILE`. Zmiana kodu: plik do woluminu i restart kontenera (panel VoltOS). `README.md` mówi o pm2 `VoltSite-API`: nieaktualne.
- Lokalnie: `npm install`, `npm start` (`node .`). Zależność `voltapi-sdk` (lokalna `file:../../BOT/VoltAPI-SDK`; na node1 kopia w `node_modules/voltapi-sdk`, identyczna z SDK z node2). Kopia SDK w woluminie trzeba odświeżać ręcznie po zmianie biblioteki.
- `.env` (sekret, `0600`): `PORT` (domyślnie 3300), `SITE_API_SECRET` (min. 32 znaki; bez niego proces kończy działanie), `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` (logowanie rekrutacji i panelu). Połączenie z bazą: tylko VoltGateway przez `voltapi-sdk` (`sdk.mongo.connect()`; klient `site-api`, scope: `VOLT-SITE`, `VOLT-MINECRAFT`, `VOLT-API`, `VOLT-LOGS`, `VOLT-BOT`). Klucze Discorda botów (`VoltCraft`, `VoltCraft-Development`) czyta z `.env` SDK (`sdk.bot.discord`).
- Start: tworzy indeks TTL `VisitsSeen.ExpireAt` i, jeśli ich brak, kolekcje `Applications`, `Blacklist`, `Users`, `Counters`, `Content`, `ContentHistory` w `VOLT-SITE` (plus indeksy). Wymaga w bramie `admin` na `VOLT-SITE`.

### Zabezpieczenia
- Każde żądanie musi mieć `Authorization: Bearer <SITE_API_SECRET>` (porównanie w stałym czasie); inaczej `401 {"error":"unauthorized"}`.
- Blokada zgadywania sekretu: adres klienta ustala `X-Real-IP` (tylko od zaufanych pośredników `TRUSTED_PROXIES`, nginx hosta; strony z tego samego hosta wołają `127.0.0.1:3300` bez nagłówka i nie są blokowane). 5 błędnych sekretów w 15 min = `403 {"error":"blocked"}` na 60 min, także z dobrym sekretem.
- Limit ciała 20 MB. Odpowiedzi JSON UTF-8; czasy w milisekundach, daty ISO (UTC); monety w `PlayersData` to `long` w tysięcznych, API oddaje je jako liczby z częścią ułamkową (`/1000`).
- Błąd obsługi = `500 {"error":"server"}`; nieznana trasa = `404 {"error":"not-found"}`. Dane nie są cache’owane w API poza: treści (`/content`, 3 s) i dostęp rekrutacyjny (`recruit-access`, 30 s); cache danych jest w VoltGateway.

### Dane, które API czyta (stan po porządkach 2026-12-13)
- **`PlayersData.Stats.AllWins` / `Stats.AllLosses`** (dawniej `AllWin`/`AllLose`): `wins`, `losses` w `/players/:nick`; topki `wygrane`, `przegrane` (sort malejąco po tych polach).
- `PlayersData.VoltEconomy`: `Level`, `Xp`, `TotalXp`, `Coins`, `VoltCoins` (monety `long`/1000); `PlayersData.VoltRanks` (`Rank`, `Expire`, `FunctionRank`), `VoltMarry.Partner`, `VoltClans.Id`, `Stats.BedWars` (`Played`, `Wins`, `Kills`, `Deaths`, `BedsBroken`, `Seasons.<nazwa>`).
- `Accounts`: `Nick`, `PlayTime` (sekundy, API oddaje ms), `Ips.RegisteredAt`, `Ips.LastLoginAt`, `Banned`, `Recover.DiscordId`. API **nie czyta** `Ips.History`.
- `Config`: `VoltRanks` (`ranks`, `default-normal`), `VoltEconomy` (`levels.first-level-xp`, `levels.xp-per-level`), `VoltHUB` (`stats-seasons`), `VoltClans` (`max-members`, `clan-levels`). Nie używa `refresh-seconds`.
- `Clans` (`_id` = numer, `Tag`, `Name`, `Members[]`, `Progress {Level, Xp}`, `Bank {Coins, VoltCoins}`, `Tax {Xp, Coins}`, `Created`, `Removed`). `Instances.Online` i `LastBeat` (liczba graczy online = suma `Online` serwerów z heartbeatem z ostatnich 30 s).
- Nick gracza: dopasowanie bez wielkości liter (`collation {locale: 'en', strength: 2}`), `^[A-Za-z0-9_]{3,16}$`.

## Struktura projektu
```text
/srv/src/voltcraft/node/voltsite-api/
├── index.js        serwer HTTP, trasy, logika (jeden plik; sekcje: gry, gracze, topki, klany, odwiedziny, zakupy, rekrutacje, treści, logowanie Discord)
├── package.json    zależność voltapi-sdk
├── .env.example    PORT, DISCORD_CLIENT_ID (i sekrety bez wartości)
└── README.md       krótki opis
```

## Przykłady kodu

Wszystkie przykłady wołane z serwera strony na tym samym hoście (`SITE_API_SECRET` z jej `.env`).

**Zapytanie do API (Node/Next.js).**
```js
const res = await fetch('http://127.0.0.1:3300/players/Gracz', {
  headers: { Authorization: `Bearer ${process.env.SITE_API_SECRET}` },
});
if (res.status === 404) return null;                 // nie ma takiego gracza
const stats = await res.json();                       // PlayerStats (tabela niżej)
```

**Topki, klany, online.**
```js
await (await fetch(`${API}/tops`, { headers })).json();        // { wygrane: [{name, value}], czas, przegrane, poziom, coiny, voltcoiny, 'klan-xp', 'klan-coiny', 'klan-voltcoiny' }
await (await fetch(`${API}/clans-ranking?by=voltcoins`, { headers })).json();   // [{ place, name, tag, value }], 10 pierwszych; by: xp|coins|voltcoins|members
await (await fetch(`${API}/online`, { headers })).json();      // { online: 123 }
```

**Odwiedziny profilu (raz dziennie na odwiedzającego).**
```js
await fetch(`${API}/visits`, { method: 'POST', headers: { ...headers, 'Content-Type': 'application/json' },
  body: JSON.stringify({ kind: 'player', key: 'Gracz', visitor: ip + ua }) });   // 204; 400 przy złych danych
```

**Zamówienie ze sklepu (realizują je wtyczki).**
```js
const r = await fetch(`${API}/purchases`, { method: 'POST', headers: { ...headers, 'Content-Type': 'application/json' },
  body: JSON.stringify({ nick: 'Gracz', product: 'ranga-vip', amount: 2, orderId: 'moje-id-123' }) });
// 201 { ok, orderId } | 200 { ok, orderId, duplicate: true } (ten sam orderId) | 400 invalid/unknown-product | 404 unknown-player
// product: 'voltcoiny' (Kind voltcoins, amount do 1e9) albo 'ranga-<idRangi>' (Kind rank, Time = 30d * amount, amount do 120)
```

**Zapis treści z panelu (szkic, publikacja, przywrócenie).**
```js
await fetch(`${API}/content/main.regulamin`, { method: 'POST', headers: { ...headers, 'Content-Type': 'application/json' },
  body: JSON.stringify({ mode: 'publish', data: { /* obiekt treści */ }, by: 'Nick', byId: '123456789012345678' }) });
// mode: draft | publish | restore | discard; odpowiedź = treść ze szkicem (readContent(key, true))
```

## Zestawienie obiektów i typów

### Endpointy
Wszystkie wymagają `Authorization: Bearer <SITE_API_SECRET>`.

| Metoda i ścieżka | Odpowiedź |
|---|---|
| `GET /online` | `{online}` |
| `GET /players/:nick` | `PlayerStats` albo 404 |
| `GET /players/:nick/exists` | `{exists, name}` |
| `GET /discord/:id` | `{nick, uuid}` konta Minecraft połączonego z kontem Discord, albo 404 `not-linked` |
| `GET /recruit-access/:id` | `{positions: [slug], override}` (role z `Config/Rekrutacje`) |
| `GET /tops` | topki (patrz przykład) |
| `GET /clans` | `[{name, tag, members, xp, coins, voltcoins}]` (bez rozwiązanych klanów) |
| `GET /clans/:tag` | `ClanStats` albo 404 |
| `GET /clans-ranking?by=` | `[{place, name, tag, value}]` |
| `GET /visits?kind=player|clan` | `[{key, monthlyVisits}]` (bieżący miesiąc, 10 pozycji) |
| `POST /visits` | 204 / 400 |
| `GET/POST /recruit/applications[/:id]` | podania (`GET ?user=<idDiscord>`; `POST` bez id = nowe, `POST /:id` = zmiana `status`, `reason`, `by`) |
| `GET/POST /recruit/open` | `{slug: bool}`; `POST {slug, open}` → 204 |
| `GET/POST /recruit/blacklist[/remove]` | blacklista; `POST {userId, slug, reason}` → 204 |
| `GET/POST /recruit/prefs/:idDiscord` | `{notifyDiscord}`; `POST {notifyDiscord: bool}` → 204 |
| `GET /content` | lista kluczy treści `[{key, updatedAt, updatedBy, hasDraft}]` |
| `GET /content/:key[?draft=1]` | `{data, draft, hasDraft, published, updatedAt, updatedBy, draftAt, draftBy}` |
| `POST /content/:key` | zapis (`mode`: draft, publish, restore, discard) |
| `GET /content/:key/history[/:id]` | historia wersji (do 100) / pełna wersja |
| `GET /panel-logs?limit=` | ostatnie wpisy `VOLT-LOGS.Panel` (1–500, domyślnie 200) |
| `GET /panel-access/:id` | `{keys, all}` |
| `GET /voltos-guild-roles` | `{main, development}` role serwerów Discord |
| `GET /voltos-roles/:id` | `{main, development}` role konta |
| `GET /auth/discord` | `{configured}` |
| `GET /auth/discord/authorize?redirect=&state=&site=` | `{url}`; `site`: `rekrutacje`, `panel`, `voltos` |
| `POST /auth/discord/login` | `{code, redirect, site}` → `{user: {id, username, name, avatar}}` |
| `POST /purchases` | zamówienie (patrz przykład) |

Adres powrotu OAuth musi pasować do `^https?://…/api/auth/discord/callback$`.

### `PlayerStats` (`GET /players/:nick`)
| Pole | Typ | Źródło |
|---|---|---|
| `name` | string | `PlayersData.Nick` / `Accounts.Nick` |
| `firstLogin`, `lastLogin` | ISO date | `Accounts.Ips.RegisteredAt`, `Ips.LastLoginAt` |
| `onlineMs` | number | `Accounts.PlayTime * 1000` |
| `rank`, `rankExpires` | string, ISO | `VoltRanks.Rank` (nazwa z `Config/VoltRanks.ranks`; `Gracz`, gdy domyślna lub wygasła) |
| `functionalRank` | string | `VoltRanks.FunctionRank` albo `Brak` |
| `wins`, `losses` | number | `Stats.AllWins`, `Stats.AllLosses` |
| `xp`, `level`, `levelXp`, `levelNeeded` | number | `VoltEconomy.TotalXp`, `Level`, `Xp` + krzywa z `Config/VoltEconomy.levels` |
| `coins`, `voltcoins` | number | `VoltEconomy.Coins/VoltCoins` / 1000 |
| `banned` | boolean | `Accounts.Banned` |
| `clan` | `{tag}` (opcjonalne) | `VoltClans.Id` → `Clans` |
| `marriedTo` | string (opcjonalne) | `VoltMarry.Partner` |
| `games` | lista 12 gier | `id`, `name`, `total`, `modes: []`, `maps: []`, `seasons[]`; dziś wypełnione tylko `bedwars` (z `Stats.BedWars`), reszta zera |

### `ClanStats` (`GET /clans/:tag`)
`id`, `tag`, `name`, `createdAt`, `maxMembers`, `xpTax`, `coinTax`, `xp`, `coins`, `voltcoins`, `members[]` (`name`, `role` `Lider`/`Zastępca`/`Członek`, `joinedAt`, `xp`, `coins`, `voltcoins` z `PlayersData.VoltClans`).

### Kolekcje zapisywane przez API
| Baza.kolekcja | `_id` | Pola |
|---|---|---|
| `VOLT-SITE.Counters` | `Applications` | `Value` (long; kolejny numer podania; dawniej `Seq`) |
| `VOLT-SITE.Applications` | numer podania (`Counters.Value`) | `Position` (slug), `Status` (`pending`/`accepted`/`rejected`), `Reason`, `CreatedAt`, `User {Id, Username, Name}`, `Answers`, `History [{At, Status, Reason, By}]` |
| `VOLT-SITE.Blacklist` | `<idDiscord>:<slug>` | `User`, `Position`, `Reason`, `At` |
| `VOLT-SITE.Users` | id Discord | `Username`, `Name`, `Avatar`, `MinecraftNick`, `FirstLogin`, `LastLogin`, `LoginCount`, `Sites[]`, `LastSite`, `NotifyDiscord` |
| `VOLT-SITE.Config` | `Rekrutacje`, `Panel` | `positions {slug: [idRoli]}`, `Open {slug: bool}`, `Override [idRoli]`, `sections {klucz: [idRoli]}` |
| `VOLT-SITE.Content` | klucz (`main.regulamin`) | `Data`, `Draft`, `UpdatedAt`, `UpdatedBy`, `DraftAt`, `DraftBy` |
| `VOLT-SITE.ContentHistory` | ObjectId | `Key`, `Data`, `At`, `By`, `ById`, `Action` |
| `VOLT-SITE.Visits` | `<kind>:<klucz>:<RRRR-MM>` | `Kind`, `Key`, `Month`, `Count` (`$inc`) |
| `VOLT-SITE.VisitsSeen` | HMAC odwiedzającego | `ExpireAt` (TTL 2 dni; bez IP) |
| `VOLT-API.Orders` | `orderId` | `Nick`, `Product`, `Amount`, `Status: "pending"`, `CreatedAt`, `Kind` (`voltcoins`/`rank`), `Rank`, `Time` (np. `60d`); realizują VoltRanks i VoltEconomy |
| `VOLT-LOGS.Panel` | ObjectId | `At`, `By`, `ById`, `Key`, `Action` (`draft`, `publish`, `restore`, `discard`, `login`), `VersionId` |

## Zmiany i zgodność z innymi projektami

#### 1.0.1 (2026-12-13): nowe nazwy pól w bazie
- **Co się zmieniło:** statystyki graczy czytane z `PlayersData.Stats.AllWins`/`AllLosses` (dawniej `AllWin`/`AllLose`; id topek `allwin`/`alllose` bez zmian); licznik numerów podań to `VOLT-SITE.Counters` `{_id: "Applications", Value}` (dawniej `Seq`).
- **Kogo dotyczy:** VoltSite-API ≤ 1.0.0 (stary kod czyta nieistniejące pola: `wins`/`losses` = 0, numeracja podań startuje od nowa), strony (`/srv/src/voltcraft/site/*`) tylko przez nazwy pól odpowiedzi (`wins`, `losses` bez zmian).
- **Co poprawić:** nic w stronach; kod API jest już zgodny (`index.js`: `top(players(), 'Stats.AllWins', …)`, `site('Counters')` `$inc: { Value: 1 }`).
- **Zgodność:** odpowiedzi API są takie same jak wcześniej; stary kod API przestaje działać poprawnie na nowej bazie.
- **Dane:** migracja bazy wykonana 2026-12-13; po stronie API nic do robienia.
