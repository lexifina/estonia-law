<!-- lawwatch: written from data/checks by the check trail; edit the records, not this page -->

# Seire: mida loetakse ja mis sellest tuli

[English](README.en.md)

Kuidas global-law seirab kõiki riike: [global-law monitoring/](https://github.com/lexifina/global-law/tree/main/monitoring). See leht teeb sama ainult ühe riigi (Eesti) kohta: iga kord, kui ametlikku allikat loetakse, millal see juhtus ja mis sellest tuli (lisatud, muudetud ja kehtetuks tunnistatud aktid). Masinloetav kuju on [data/checks/](../data/checks/) (JSON Lines, skeem `lexifina-check/1`), `git log`-is `Kind: check` commit'idena ja kuude kaupa kaustas [checks/](checks/).

**Viimane kontroll:** 2026-12-23 05:19 UTC, Euroopa Liidu Väljaannete Talitus (Eesti meetmed EL-i direktiivide ülevõtmiseks): loetud 11 aadressi; lisatud 0, muudetud 0, eemaldatud 0; muutusi ei ole; avaldamata 34, neist põhjuseta 0.

## Allikad

| Allikas | Kaustad | Kui tihti | Viimane õnnestunud kontroll | Viimane tulemus | Seis |
| --- | --- | --- | --- | --- | --- |
| [Riigi Teataja (terviktekstid)](https://www.riigiteataja.ee) | `ps/`, `seadused/` | iga päev | 2026-12-20 07:49 UTC | allikas ei vastanud | jälgitakse: üks päring iga 6 sekundi järel (selle API piirab vastatavate päringute arvu); siinsed tekstid, mis pärinevad Riigi Teataja andmete koopiatest (legalize-ee, lahend.ee: vt PLAN.md), viiakse parandusega vastavusse Riigi Teataja enda XML-iga, nagu tools/build.py selle kirjutab |
| [Riigikogu avaandmed (eelnõud ja vastuvõetud seadused)](https://api.riigikogu.ee) | `riigikogu/` | iga päev | 2026-12-23 05:18 UTC | leiti muutusi | jälgitakse: eelnõud ja vastuvõetud seadused, üks päring iga 3 sekundi järel (API piirab päringute hulka); riigikogu/ hääletusi, stenogramme ja dokumente veel ei võrrelda; uute seaduste vastuvõetud tekste siia veel ei kirjutata (neid lugenud tööriist on kadunud) |
| [Tartu Linnavolikogu dokumendiregister](https://info.raad.tartu.ee/dhs.nsf/volmaarused) | `kov/tartu/` | — | — | — | veel ei jälgita: selle robots.txt keelab igasuguse automaatse lugemise (Disallow: /), seega seda ei loeta; Riigi Teataja avaldab volikogu määrused, kuid mitte otsuseid |
| [Euroopa Liidu Väljaannete Talitus (Eesti meetmed EL-i direktiivide ülevõtmiseks)](https://publications.europa.eu/webapi/rdf/sparql) | `eu-nim/` | iga päev | 2026-12-23 05:19 UTC | muutusi ei ole | jälgitakse: ainult meetmete kirjed; nende tekstid on Riigi Teatajas |

## Viimased 30 päeva

| Algus (UTC) | Allikas | Loetud | Lisatud | Muudetud | Eemaldatud | Avaldamata (põhjuseta) | Tulemus | Commit'id |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| [2026-12-23 05:18](checks/2026-12.md#ee-eu-nim-20261223t051808z) | eu-nim | 11 | 0 | 0 | 0 | 34 (0) | muutusi ei ole | — |
| [2026-12-23 05:16](checks/2026-12.md#ee-riigikogu-20261223t051634z) | riigikogu | 21 | 1 | 1 | 0 | 399 (0) | leiti muutusi | [2](https://github.com/lexifina/estonia-law/compare/28e2868b6f42...52556cc6dbff) |
| [2026-12-23 05:00](checks/2026-12.md#ee-riigi-teataja-20261223t050006z) | riigi-teataja | 16 | 0 | 0 | 0 | 41 (0) | allikas ei vastanud | — |
| [2026-12-22 15:00](checks/2026-12.md#ee-riigi-teataja-20261222t150002z) | riigi-teataja | 16 | 0 | 0 | 0 | 40 (0) | allikas ei vastanud | — |
| [2026-12-22 14:00](checks/2026-12.md#ee-riigi-teataja-20261222t140002z) | riigi-teataja | 15 | 0 | 0 | 0 | 37 (0) | allikas ei vastanud | — |
| [2026-12-22 13:00](checks/2026-12.md#ee-riigi-teataja-20261222t130002z) | riigi-teataja | 15 | 0 | 0 | 0 | 34 (0) | allikas ei vastanud | — |
| [2026-12-22 12:00](checks/2026-12.md#ee-riigi-teataja-20261222t120002z) | riigi-teataja | 14 | 0 | 0 | 0 | 32 (0) | allikas ei vastanud | — |
| [2026-12-22 11:00](checks/2026-12.md#ee-riigi-teataja-20261222t110002z) | riigi-teataja | 11 | 0 | 0 | 0 | 31 (0) | allikas ei vastanud | — |
| [2026-12-22 10:00](checks/2026-12.md#ee-riigi-teataja-20261222t100002z) | riigi-teataja | 14 | 0 | 0 | 0 | 31 (0) | allikas ei vastanud | — |
| [2026-12-22 09:00](checks/2026-12.md#ee-riigi-teataja-20261222t090002z) | riigi-teataja | 14 | 0 | 0 | 0 | 28 (0) | allikas ei vastanud | — |
| [2026-12-22 08:00](checks/2026-12.md#ee-riigi-teataja-20261222t080002z) | riigi-teataja | 15 | 0 | 0 | 0 | 26 (0) | allikas ei vastanud | — |
| [2026-12-22 05:17](checks/2026-12.md#ee-eu-nim-20261222t051739z) | eu-nim | 11 | 0 | 0 | 0 | 34 (0) | muutusi ei ole | — |
| [2026-12-22 05:16](checks/2026-12.md#ee-riigikogu-20261222t051634z) | riigikogu | 21 | 0 | 0 | 0 | 398 (0) | muutusi ei ole | — |
| [2026-12-22 05:00](checks/2026-12.md#ee-riigi-teataja-20261222t050006z) | riigi-teataja | 16 | 0 | 0 | 0 | 23 (0) | allikas ei vastanud | — |
| [2026-12-21 15:00](checks/2026-12.md#ee-riigi-teataja-20261221t150001z) | riigi-teataja | 15 | 0 | 0 | 0 | 23 (0) | allikas ei vastanud | — |
| [2026-12-21 14:00](checks/2026-12.md#ee-riigi-teataja-20261221t140002z) | riigi-teataja | 15 | 0 | 0 | 0 | 18 (0) | allikas ei vastanud | — |
| [2026-12-21 13:00](checks/2026-12.md#ee-riigi-teataja-20261221t130001z) | riigi-teataja | 14 | 0 | 0 | 0 | 16 (0) | allikas ei vastanud | — |
| [2026-12-21 12:00](checks/2026-12.md#ee-riigi-teataja-20261221t120001z) | riigi-teataja | 15 | 0 | 0 | 0 | 15 (0) | allikas ei vastanud | — |
| [2026-12-21 11:00](checks/2026-12.md#ee-riigi-teataja-20261221t110002z) | riigi-teataja | 15 | 0 | 0 | 0 | 15 (0) | allikas ei vastanud | — |
| [2026-12-21 10:16](checks/2026-12.md#ee-riigikogu-20261221t101618z) | riigikogu | 23 | 0 | 7 | 0 | 398 (0) | leiti muutusi | [7](https://github.com/lexifina/estonia-law/compare/bc8b34699f3a...ea2f4148ea5c) |
| [2026-12-21 10:00](checks/2026-12.md#ee-riigi-teataja-20261221t100001z) | riigi-teataja | 14 | 0 | 0 | 0 | 13 (0) | allikas ei vastanud | — |
| [2026-12-21 09:16](checks/2026-12.md#ee-riigikogu-20261221t091634z) | riigikogu | 6 | 0 | 0 | 0 | 0 (0) | allikas ei vastanud | — |
| [2026-12-21 09:00](checks/2026-12.md#ee-riigi-teataja-20261221t090006z) | riigi-teataja | 16 | 0 | 0 | 0 | 12 (0) | allikas ei vastanud | — |
| [2026-12-21 08:16](checks/2026-12.md#ee-riigikogu-20261221t081633z) | riigikogu | 6 | 0 | 0 | 0 | 0 (0) | allikas ei vastanud | — |
| [2026-12-21 08:00](checks/2026-12.md#ee-riigi-teataja-20261221t080003z) | riigi-teataja | 16 | 0 | 0 | 0 | 11 (0) | allikas ei vastanud | — |
| [2026-12-21 05:17](checks/2026-12.md#ee-eu-nim-20261221t051718z) | eu-nim | 11 | 0 | 0 | 0 | 34 (0) | muutusi ei ole | — |
| [2026-12-21 05:16](checks/2026-12.md#ee-riigikogu-20261221t051633z) | riigikogu | 6 | 0 | 0 | 0 | 0 (0) | allikas ei vastanud | — |
| [2026-12-21 05:00](checks/2026-12.md#ee-riigi-teataja-20261221t050005z) | riigi-teataja | 16 | 1 | 4 | 0 | 9 (0) | allikas ei vastanud | — |
| [2026-12-20 07:50](checks/2026-12.md#ee-eu-nim-20261220t075017z) | eu-nim | 11 | 0 | 0 | 0 | 34 (0) | muutusi ei ole | — |
| [2026-12-20 07:49](checks/2026-12.md#ee-riigikogu-20261220t074906z) | riigikogu | 22 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-12-20 05:00](checks/2026-12.md#ee-riigi-teataja-20261220t050007z) | riigi-teataja | 451 | 0 | 0 | 0 | 218 (0) | muutusi ei ole | — |
| [2026-12-19 08:00](checks/2026-12.md#ee-riigikogu-20261219t080002z) | riigikogu | 21 | 0 | 1 | 0 | 392 (0) | leiti muutusi | [1](https://github.com/lexifina/estonia-law/compare/dc1b3baf3f7c...6e6a6bbd51eb) |
| [2026-12-19 07:09](checks/2026-12.md#ee-eu-nim-20261219t070914z) | eu-nim | 11 | 0 | 20 | 0 | 34 (0) | leiti muutusi | — |
| [2026-12-19 07:08](checks/2026-12.md#ee-riigikogu-20261219t070830z) | riigikogu | 6 | 0 | 0 | 0 | 0 (0) | allikas ei vastanud | — |
| [2026-12-19 05:00](checks/2026-12.md#ee-riigi-teataja-20261219t050008z) | riigi-teataja | 439 | 0 | 0 | 0 | 194 (0) | muutusi ei ole | — |
| [2026-12-18 06:37](checks/2026-12.md#ee-eu-nim-20261218t063706z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-18 06:31](checks/2026-12.md#ee-riigikogu-20261218t063130z) | riigikogu | 21 | 2 | 7 | 0 | 392 (0) | leiti muutusi | [9](https://github.com/lexifina/estonia-law/compare/02cba61fc420...995fce0fa932) |
| [2026-12-18 05:00](checks/2026-12.md#ee-riigi-teataja-20261218t050007z) | riigi-teataja | 426 | 0 | 0 | 0 | 133 (0) | muutusi ei ole | — |
| [2026-12-17 07:23](checks/2026-12.md#ee-eu-nim-20261217t072310z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-17 07:21](checks/2026-12.md#ee-riigikogu-20261217t072135z) | riigikogu | 21 | 2 | 44 | 0 | 392 (0) | leiti muutusi | [46](https://github.com/lexifina/estonia-law/compare/a5ac2246a0c1...45507e31f740) |
| [2026-12-17 05:00](checks/2026-12.md#ee-riigi-teataja-20261217t050009z) | riigi-teataja | 441 | 0 | 1 | 0 | 133 (0) | leiti muutusi | [2](https://github.com/lexifina/estonia-law/compare/0c4e91784ebb...a5ac2246a0c1) |
| [2026-12-16 06:24](checks/2026-12.md#ee-eu-nim-20261216t062414z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-16 06:22](checks/2026-12.md#ee-riigikogu-20261216t062242z) | riigikogu | 21 | 1 | 7 | 0 | 392 (0) | leiti muutusi | [8](https://github.com/lexifina/estonia-law/compare/508346f889e2...35c4f0070c5f) |
| [2026-12-16 05:00](checks/2026-12.md#ee-riigi-teataja-20261216t050007z) | riigi-teataja | 429 | 0 | 0 | 0 | 359 (0) | muutusi ei ole `verify-differ` `audit-disagrees` | — |
| [2026-12-15 07:16](checks/2026-12.md#ee-eu-nim-20261215t071636z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-15 07:15](checks/2026-12.md#ee-riigikogu-20261215t071501z) | riigikogu | 21 | 4 | 18 | 0 | 394 (0) | leiti muutusi | [25](https://github.com/lexifina/estonia-law/compare/e89345adc469...59dd5a120b86) |
| [2026-12-15 05:00](checks/2026-12.md#ee-riigi-teataja-20261215t050007z) | riigi-teataja | 433 | 1 | 0 | 0 | 133 (0) | leiti muutusi `audit-disagrees` | — |
| [2026-12-14 06:46](checks/2026-12.md#ee-eu-nim-20261214t064633z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-14 06:45](checks/2026-12.md#ee-riigikogu-20261214t064529z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-12-14 05:00](checks/2026-12.md#ee-riigi-teataja-20261214t050007z) | riigi-teataja | 441 | 1 | 12 | 0 | 133 (0) | leiti muutusi | [3](https://github.com/lexifina/estonia-law/compare/d9f12da79efc...28c951a83f00) |
| [2026-12-13 07:26](checks/2026-12.md#ee-eu-nim-20261213t072637z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-13 07:25](checks/2026-12.md#ee-riigikogu-20261213t072530z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-12-13 05:00](checks/2026-12.md#ee-riigi-teataja-20261213t050007z) | riigi-teataja | 433 | 0 | 0 | 0 | 140 (0) | muutusi ei ole | — |
| [2026-12-12 06:10](checks/2026-12.md#ee-eu-nim-20261212t061034z) | eu-nim | 11 | 20 | 0 | 0 | 14 (0) | leiti muutusi | [20](https://github.com/lexifina/estonia-law/compare/c2139ccfd6e8...f800b4a2ea5f) |
| [2026-12-12 06:09](checks/2026-12.md#ee-riigikogu-20261212t060906z) | riigikogu | 21 | 0 | 3 | 0 | 392 (0) | leiti muutusi | [3](https://github.com/lexifina/estonia-law/compare/01c60fab33d2...c2139ccfd6e8) |
| [2026-12-12 05:00](checks/2026-12.md#ee-riigi-teataja-20261212t050007z) | riigi-teataja | 456 | 0 | 0 | 0 | 140 (0) | leiti muutusi | [3](https://github.com/lexifina/estonia-law/compare/cef0007f8c4a...01c60fab33d2) |
| [2026-12-11 07:51](checks/2026-12.md#ee-eu-nim-20261211t075129z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-11 07:49](checks/2026-12.md#ee-riigikogu-20261211t074953z) | riigikogu | 21 | 3 | 12 | 0 | 401 (0) | leiti muutusi | [17](https://github.com/lexifina/estonia-law/compare/80cf05141641...8785ac53519c) |
| [2026-12-11 05:00](checks/2026-12.md#ee-riigi-teataja-20261211t050008z) | riigi-teataja | 1065 | 0 | 1 | 0 | 131 (0) | leiti muutusi | [1](https://github.com/lexifina/estonia-law/compare/0665e44682b5...80cf05141641) |
| [2026-12-10 05:31](checks/2026-12.md#ee-eu-nim-20261210t053119z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-10 05:29](checks/2026-12.md#ee-riigikogu-20261210t052941z) | riigikogu | 21 | 0 | 15 | 0 | 392 (0) | leiti muutusi | [15](https://github.com/lexifina/estonia-law/compare/d30f509573c1...e25150aceb27) |
| [2026-12-10 05:00](checks/2026-12.md#ee-riigi-teataja-20261210t050009z) | riigi-teataja | 59 | 0 | 0 | 0 | 19 (0) | muutusi ei ole | — |
| [2026-12-09 15:42](checks/2026-12.md#ee-eu-nim-20261209t154246z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-09 15:41](checks/2026-12.md#ee-riigikogu-20261209t154118z) | riigikogu | 21 | 0 | 41 | 0 | 406 (0) | leiti muutusi | [41](https://github.com/lexifina/estonia-law/compare/dde753adbbce...50b437c6fb69) |
| [2026-12-09 14:56](checks/2026-12.md#ee-riigi-teataja-20261209t145610z) | riigi-teataja | 61 | 2 | 0 | 0 | 29 (0) | leiti muutusi | — |
| [2026-12-08 06:10](checks/2026-12.md#ee-eu-nim-20261208t061022z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-08 06:08](checks/2026-12.md#ee-riigikogu-20261208t060851z) | riigikogu | 21 | 5 | 25 | 0 | 403 (0) | leiti muutusi | [31](https://github.com/lexifina/estonia-law/compare/1dc1f1cb6d64...23aa3208c70b) |
| [2026-12-08 05:00](checks/2026-12.md#ee-riigi-teataja-20261208t050011z) | riigi-teataja | 62 | 0 | 0 | 0 | 18 (0) | muutusi ei ole `audit-disagrees` | — |
| [2026-12-07 08:00](checks/2026-12.md#ee-eu-nim-20261207t080003z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-07 05:44](checks/2026-12.md#ee-eu-nim-20261207t054427z) | eu-nim | 4 | 0 | 0 | 0 | 0 (0) | allikas ei vastanud | — |
| [2026-12-07 05:43](checks/2026-12.md#ee-riigikogu-20261207t054320z) | riigikogu | 21 | 0 | 0 | 0 | 398 (0) | muutusi ei ole | — |
| [2026-12-07 05:00](checks/2026-12.md#ee-riigi-teataja-20261207t050010z) | riigi-teataja | 42 | 0 | 0 | 0 | 34 (0) | muutusi ei ole `audit-disagrees` | — |
| [2026-12-06 09:00](checks/2026-12.md#ee-eu-nim-20261206t090003z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-06 05:36](checks/2026-12.md#ee-eu-nim-20261206t053608z) | eu-nim | 4 | 0 | 0 | 0 | 0 (0) | allikas ei vastanud | — |
| [2026-12-06 05:35](checks/2026-12.md#ee-riigikogu-20261206t053501z) | riigikogu | 21 | 0 | 0 | 0 | 398 (0) | muutusi ei ole | — |
| [2026-12-06 05:01](checks/2026-12.md#ee-riigi-teataja-20261206t050136z) | riigi-teataja | 50 | 1 | 1 | 0 | 18 (0) | leiti muutusi | — |
| [2026-12-05 05:15](checks/2026-12.md#ee-eu-nim-20261205t051516z) | eu-nim | 15 | 1 | 0 | 0 | 14 (0) | leiti muutusi | [1](https://github.com/lexifina/estonia-law/compare/b3a5d776af36...50c9161ea9ef) |
| [2026-12-05 05:14](checks/2026-12.md#ee-riigikogu-20261205t051411z) | riigikogu | 21 | 0 | 0 | 0 | 398 (0) | muutusi ei ole `audit-disagrees` | — |
| [2026-12-05 05:00](checks/2026-12.md#ee-riigi-teataja-20261205t050009z) | riigi-teataja | 46 | 0 | 0 | 0 | 18 (0) | muutusi ei ole `audit-disagrees` | — |
| [2026-12-04 05:44](checks/2026-12.md#ee-eu-nim-20261204t054418z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-04 05:42](checks/2026-12.md#ee-riigikogu-20261204t054244z) | riigikogu | 21 | 0 | 6 | 0 | 398 (0) | leiti muutusi | [6](https://github.com/lexifina/estonia-law/compare/a6b26c39e983...017aa588a232) |
| [2026-12-04 05:00](checks/2026-12.md#ee-riigi-teataja-20261204t050007z) | riigi-teataja | 36 | 0 | 1 | 0 | 36 (0) | leiti muutusi | — |
| [2026-12-03 05:46](checks/2026-12.md#ee-eu-nim-20261203t054635z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-03 05:45](checks/2026-12.md#ee-riigikogu-20261203t054528z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-12-03 05:00](checks/2026-12.md#ee-riigi-teataja-20261203t050007z) | riigi-teataja | 63 | 0 | 0 | 0 | 29 (0) | muutusi ei ole `audit-disagrees` | — |
| [2026-12-02 08:00](checks/2026-12.md#ee-riigi-teataja-20261202t080002z) | riigi-teataja | 56 | 0 | 0 | 0 | 18 (0) | leiti muutusi | [2](https://github.com/lexifina/estonia-law/compare/f0b43c599b4c...c7cf59f4545b) |
| [2026-12-02 05:17](checks/2026-12.md#ee-eu-nim-20261202t051717z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | leiti muutusi | [10](https://github.com/lexifina/estonia-law/compare/c61bd3caf6e8...36fc9c75f121) |
| [2026-12-02 05:16](checks/2026-12.md#ee-riigikogu-20261202t051609z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-12-02 05:00](checks/2026-12.md#ee-riigi-teataja-20261202t050006z) | riigi-teataja | 14 | 0 | 0 | 0 | 9 (0) | allikas ei vastanud | — |
| [2026-12-01 06:25](checks/2026-12.md#ee-eu-nim-20261201t062558z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-12-01 06:24](checks/2026-12.md#ee-riigikogu-20261201t062426z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | leiti muutusi | [1](https://github.com/lexifina/estonia-law/compare/dc1f0af748c6...66796891beb7) |
| [2026-12-01 05:00](checks/2026-12.md#ee-riigi-teataja-20261201t050007z) | riigi-teataja | 63 | 0 | 11 | 0 | 29 (0) | leiti muutusi `verify-differ` | — |
| [2026-11-30 05:23](checks/2026-11.md#ee-eu-nim-20261130t052310z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-30 05:22](checks/2026-11.md#ee-riigikogu-20261130t052204z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-11-30 05:00](checks/2026-11.md#ee-riigi-teataja-20261130t050006z) | riigi-teataja | 48 | 0 | 0 | 0 | 18 (0) | muutusi ei ole | — |
| [2026-11-29 05:11](checks/2026-11.md#ee-eu-nim-20261129t051117z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-29 05:10](checks/2026-11.md#ee-riigikogu-20261129t051013z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-11-29 05:00](checks/2026-11.md#ee-riigi-teataja-20261129t050005z) | riigi-teataja | 47 | 0 | 0 | 0 | 18 (0) | leiti muutusi | [1](https://github.com/lexifina/estonia-law/compare/8d81beb09a69...97c7ee8009ca) |
| [2026-11-28 05:44](checks/2026-11.md#ee-eu-nim-20261128t054451z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-28 05:43](checks/2026-11.md#ee-riigikogu-20261128t054321z) | riigikogu | 21 | 0 | 10 | 0 | 392 (0) | leiti muutusi | [10](https://github.com/lexifina/estonia-law/compare/92e5777d638c...372f73b20d2d) |
| [2026-11-28 05:00](checks/2026-11.md#ee-riigi-teataja-20261128t050005z) | riigi-teataja | 43 | 0 | 0 | 0 | 33 (0) | muutusi ei ole | — |
| [2026-11-27 05:44](checks/2026-11.md#ee-eu-nim-20261127t054459z) | eu-nim | 12 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-27 05:43](checks/2026-11.md#ee-riigikogu-20261127t054327z) | riigikogu | 21 | 9 | 10 | 0 | 392 (0) | leiti muutusi | [20](https://github.com/lexifina/estonia-law/compare/06f3eaf58e5a...63485a9b00b6) |
| [2026-11-27 05:00](checks/2026-11.md#ee-riigi-teataja-20261127t050004z) | riigi-teataja | 44 | 0 | 6 | 0 | 32 (0) | leiti muutusi | — |
| [2026-11-26 05:13](checks/2026-11.md#ee-eu-nim-20261126t051356z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-26 05:12](checks/2026-11.md#ee-riigikogu-20261126t051213z) | riigikogu | 21 | 1 | 30 | 0 | 392 (0) | leiti muutusi | [31](https://github.com/lexifina/estonia-law/compare/8fee00e8b60e...76a562a246cf) |
| [2026-11-26 05:00](checks/2026-11.md#ee-riigi-teataja-20261126t050005z) | riigi-teataja | 46 | 0 | 0 | 0 | 18 (0) | muutusi ei ole | — |
| [2026-11-25 05:11](checks/2026-11.md#ee-eu-nim-20261125t051115z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-25 05:09](checks/2026-11.md#ee-riigikogu-20261125t050943z) | riigikogu | 21 | 2 | 19 | 0 | 395 (0) | leiti muutusi | [21](https://github.com/lexifina/estonia-law/compare/3383a13d004c...4e58c3fe1772) |
| [2026-11-25 05:00](checks/2026-11.md#ee-riigi-teataja-20261125t050003z) | riigi-teataja | 45 | 0 | 0 | 0 | 18 (0) | muutusi ei ole | — |
| [2026-11-24 05:10](checks/2026-11.md#ee-eu-nim-20261124t051017z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-24 05:09](checks/2026-11.md#ee-riigikogu-20261124t050912z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-11-24 05:00](checks/2026-11.md#ee-riigi-teataja-20261124t050001z) | riigi-teataja | 46 | 0 | 0 | 0 | 18 (0) | muutusi ei ole | — |
| [2026-11-23 22:42](checks/2026-11.md#ee-eu-nim-20261123t224202z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | muutusi ei ole | — |
| [2026-11-23 22:40](checks/2026-11.md#ee-riigikogu-20261123t224056z) | riigikogu | 21 | 0 | 0 | 0 | 392 (0) | muutusi ei ole | — |
| [2026-11-23 21:49](checks/2026-11.md#ee-riigi-teataja-20261123t214924z) | riigi-teataja | 74 | 0 | 0 | 0 | 18 (0) | leiti muutusi | [45](https://github.com/lexifina/estonia-law/compare/b4648e5829a2...6346b05da7f5) |
| [2026-11-23 21:47](checks/2026-11.md#ee-eu-nim-20261123t214749z) | eu-nim | 11 | 0 | 0 | 0 | 14 (0) | leiti muutusi | [9](https://github.com/lexifina/estonia-law/compare/5ed2f842869e...703326cc8062) |
| [2026-11-23 21:46](checks/2026-11.md#ee-riigikogu-20261123t214614z) | riigikogu | 21 | 2 | 4 | 0 | 400 (0) | leiti muutusi | [62](https://github.com/lexifina/estonia-law/compare/27f2436e23ba...5ed2f842869e) |
| [2026-11-23 21:21](checks/2026-11.md#ee-riigi-teataja-20261123t212128z) | riigi-teataja | 54 | 0 | 0 | 0 | 35 (0) | leiti muutusi `verify-differ` `audit-disagrees` | [3](https://github.com/lexifina/estonia-law/compare/5b6a11ff7ec4...27f2436e23ba) |
| [2026-11-23 10:12](checks/2026-11.md#ee-eu-nim-20261123t101202z) | eu-nim | 1 | 0 | 0 | 0 | 23 (0) | muutusi ei ole | — |
| [2026-11-23 10:11](checks/2026-11.md#ee-riigikogu-20261123t101115z) | riigikogu | 16 | 0 | 0 | 0 | 457 (0) | muutusi ei ole | — |
| [2026-11-23 09:53](checks/2026-11.md#ee-riigi-teataja-20261123t095348z) | riigi-teataja | 77 | 0 | 0 | 0 | 21 (0) | muutusi ei ole `publish-lag` | — |

## Kontrolli ise

```
python tools/checktrail.py                      # iga allika viimane kontroll
python tools/checktrail.py --day 2026-11-23     # ühe päeva kõik kontrollid
python tools/checktrail.py --act <id>           # millal akti nähti ja avaldati
git log --grep='^Kind: check' --format='%ci %s'  # kontrollid ajaloos
```

Õigusjõud on ainult ametlikul avaldamisel (Riigi Teataja); siinsed tekstid on koopiad lugemiseks ja otsimiseks.
