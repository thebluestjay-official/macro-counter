# Makro: handoff for agents

A Polish macro-tracking web app used on a phone. One file: `index.html` (HTML, CSS and JS inline). Served by GitHub Pages and installable as an app (`sw.js` is network-first, so a push reaches the phone on next open).

- Repo: https://github.com/thebluestjay-official/macro-counter (branch `main`)
- Live: https://thebluestjay-official.github.io/macro-counter/
- Logged data lives only in the phone's `localStorage` (key `macro-meals-v1`). Never add servers, analytics, accounts or API calls.

## Product rules (the owner's, keep them)

- **Never show calories.** Tracked: protein (`p`), carbs (`c`, "węgle"), fat (`f`), plus fiber `fi`, magnesium `mg`, iron `fe`, calcium `ca`, vitamin D `vd`, omega-3 `om` (mg). Background only: `vc`, `ve`, `vk`, `k`, unsaturated fat `uf`.
- All UI text in Polish, metric units. No helper/explanatory text on screens; short labels that don't repeat.
- **Macro before micro** in every tag and hint (a banana is "+27 g węgli" first, magnesium second).
- Carbs are pink, fat is orange, protein purple.
- Obiad is the biggest meal. Meals: śniadanie until 13:00, obiad until 17:00, kolacja after. The day resets at 2:00.
- Product names never contain store names (no "Lidl", "Biedronka"). Restaurant dishes do get the restaurant in brackets, e.g. `Megapocket (KFC)`.
- Portions are the owner's real ones, not textbook ones: sandwiches are 1 kromka; mozzarella sandwich = half a ball (they eat two); mozzarella alone = whole ball. Ask when unsure.
- Cottage cheese (serek wiejski) is savoury, never suggested for porridge.

## How foods are stored

A food is one object, values **per portion** (not per 100 g):

```js
{id:'m57', n:'Odżywka białkowa WPC', s:'10 g (1/3 saszetki)', cat:'dodatki', p:7.6, c:0.8, f:0.5, ca:40}
```

- `id`: next free `mNN` (look for the highest `id:'m..'` in `NEW_FOODS`).
- `n`: name, `s`: portion description shown under the name.
- `cat`: one of `owoce`, `warzywa`, `nabial`, `dodatki`, `maly` (small meals: breakfast/kolacja), `obiad`, `slodycze`, `suple`. Only owoce, warzywa, nabial, dodatki and suple are offered as suggestions.
- Omit keys that are 0. Round to 1 decimal.

Related lookups (add the new id where it applies):

- `CATPORA` / `IDPORA`: which meal a food fits (`maly`, `obiad`, `oba`). Add to `IDPORA` only when it differs from its category's default.
- `SMAK`: `'sl'` sweet or `'wy'` savoury, so porridge doesn't get mozzarella suggested. Leave out neutral foods.
- `GRP_ID`: 7-day summary groups. Only `owoce`, `warzywa`, `ryba` are shown; `''` means none.

## Adding foods so existing phones get them

Users keep their own copy of the food list in localStorage, so a new food needs a data migration:

1. Append the object to `NEW_FOODS`.
2. Find the newest migration block (`if(!(S.v>=N)){` with the highest N) and add a new one above it for N+1:
   ```js
   if(!(S.v>=20)){const x=NEW_FOODS.find(f=>f.id==='m58');if(!S.foods.some(f=>f.id==='m58'||f.n.toLowerCase()===x.n.toLowerCase()))S.foods.push({...x})}
   ```
   To correct an existing food, only overwrite it if the user hasn't edited it (match on an old value, as the v16 block does).
3. Bump `if(S.v<N)S.v=N;` and the default state's `v:N` to the new N.
4. Syntax check: extract the `<script>` body and run `node --check` on it.
5. Commit (message in Polish is fine) and push to `main`.

There is also a private claude.ai artifact copy of the same file; the main session updates it, a subagent can skip it.

## Estimating from photos or labels

- **Label photo:** use the table. Scale per-100 g values to the portion the user names. Calcium/iron/vit D are often on the label too.
- **Plate or restaurant photo:** identify the dish, estimate weight from plate size and typical restaurant portions, then use standard nutrition data. Say it is an estimate and show your assumed weight so the user can correct it.
- Fill micros you can reasonably estimate (fiber, magnesium, iron, calcium, potassium, omega-3 for fish); skip ones you'd be guessing wildly.
- Sanity check: 4·p + 4·c + 9·f should be close to the label's kcal (don't show kcal to the user).
