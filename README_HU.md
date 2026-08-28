🇬🇧 English | [🇭🇺 Magyar](README.md)

# backend-practicing

Ez a repó a backend fejlesztés gyakorlására szolgáló terep — itt kísérletezem különböző technológiákkal és keretrendszerekkel, hogy elmélyítsem a tudásomat, és egymás mellett tudjam összehasonlítani a megközelítéseket.

## A repó célja

Ellentétben egy éles projekttel, ez a repó szándékosan egy **sandbox**. Minden branch egy külön tanulási irányt képvisel, amely egy adott technológiai stack vagy keretrendszer elmélyült megismerésére fókuszál. A cél, hogy mindegyikkel annyi gyakorlati tapasztalatot és magabiztosságot szerezzek, hogy megalapozott döntéseket tudjak hozni, amikor ezeket valós projekteken alkalmazom — például a itt megszerzett NestJS-es és Spring Boot-os tapasztalat közvetlenül hasznosul a saját SaaS projektjeimben is.

## Branch struktúra

Jelenleg **három aktív branch** van, mindegyik egy másik stack-et gyakorol:

### `nodejs`
Nyers Node.js gyakorlás, framework nélkül (vagy minimális eszközökkel). A cél itt az alapok megértése — HTTP kezelés, routing, middleware logika, request/response életciklus — anélkül, hogy olyan absztrakciókra támaszkodnék, amiket egy NestJS vagy Express normál esetben biztosítana. Ez a branch egy szilárd, alacsony szintű alapozást ad, mielőtt magasabb szintű eszközökre hagyatkoznék.

### `nestjs`
NestJS gyakorlás — modulok, controllerek, service-ek, dependency injection (az IoC konténer), DTO-k és validáció. Itt épül egy CRUD API (jelenleg egy Tasks CRUD), amit közvetlenül a Spring Boot-os hátteremhez hasonlítva tanulok — sok fogalom (IoC, moduláris felépítés, decorator-ök) meglepően jól megfeleltethető annak, amit már a Spring-es világból ismerek.

### `spring-boot`
Spring Boot gyakorlás, egy **Udemy kurzus** menetét követve. A kurzus leckéi és feladatai határozzák meg, hogy mi épül fel ezen a branchen, a fókuszban a réteges architektúrával (controller–service–repository), a JPA/Hibernate-tel és a hozzá kapcsolódó best practice-ekkel.

## Váltás a branchek között

```bash
# Összes branch listázása
git branch -a

# Váltás egy adott branchre
git checkout nodejs
git checkout nestjs
git checkout spring-boot

# Egy még helyben nem létező branch lehúzása
git fetch origin
git checkout -b spring-boot origin/spring-boot
```

Mivel ezek a branchek egymástól független gyakorlási irányokat képviselnek (és nem lesznek egymásba mergelve), érdemes branch-váltás előtt `git status`-szal ellenőrizni, hogy tiszta working directory-ból indulsz-e.

## Megjegyzések

- Minden branch önmagában áll — a kód, a függőségek és a struktúra szándékosan eltér köztük.
- A commit history az egyes brancheken belül inkább fokozatos tanulási lépéseket tükröz, mint egy egységes feature roadmapet.
- A repó várhatóan idővel bővül majd, ahogy új technológiák vagy keretrendszerek kerülnek be új branchekként.
