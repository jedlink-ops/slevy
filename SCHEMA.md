# Formát data.json

Appka (`index.html`) si při otevření načte `data.json`. Ranní úkol soubor celý přepíše čerstvými daty.

```
{
  "updated": "2026-12-03T06:30:00+01:00",     // ISO čas aktualizace
  "keys": { "maslo": {"label":"Máslo 250 g","unit":"Kč/250 g"}, ... },   // skupiny pro srovnání obchodů
  "items": [ ... ],      // potraviny z letáků
  "fuel": [ ... ],       // čerpací stanice
  "eshop": [ ... ],      // nabídky e-shopů
  "eshopNote": "text, když je eshop prázdný",
  "sources": [ {"title":"...","url":"https://..."} ]
}
```

## items (letáky)
`{"s":"Albert","n":"Kuře bez drobů","per":"1 kg","p":49.90,"k":"kure","c":49.90,"loy":"aplikace Můj Albert","note":"při koupi 2 ks","f":"2026-12-02","t":"2026-12-08"}`

- `s` obchod, `n` název, `per` balení, `p` cena za balení v Kč
- `f`, `t` platnost od–do (ISO datum, včetně)
- `k` klíč skupiny z `keys` – jen když jde stejný produkt srovnat mezi obchody; `c` je cena přepočtená na jednotku skupiny (Kč/kg, Kč/ks, ...)
- `loy` jen když je potřeba věrnostní karta / aplikace; `note` krátká podmínka

## fuel
`{"brand":"Prim","place":"Králův Dvůr, Plzeňská 396","km":1.7,"n95":35.90,"diesel":40.90,"n95Upd":"2026-11-24","dieselUpd":null,"note":null}` – `km` od Berouna, chybějící cena = `null`. `n95Upd`/`dieselUpd` = datum poslední aktualizace ceny (ISO), když ho zdroj uvádí nebo jde dopočítat ze stáří v dnech; jinak `null` a appka ukáže „datum neuvedeno“. Datum nikdy nevymýšlej.

## eshop
`{"shop":"Alza","name":"Bosch GSR 12V-15","group":"Bosch GSR 12V-15","price":2990,"orig":3990,"real":18,"ship":0,"url":"https://...","until":"2026-12-06","note":"sleva dne"}`

- `group` stejný produkt u více e-shopů se zobrazí v jedné kartě a seřadí podle ceny s dopravou (`ship`)
- `real` je reálná sleva v % podle historie ceny (Hlídač shopů), když ji jde zjistit
