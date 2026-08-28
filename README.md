# backend-practicing

Ez a repó a backend fejlesztés gyakorlására szolgál — különböző technológiákkal és keretrendszerekkel kísérletezem benne, hogy elmélyítsem a tudásomat és összehasonlítsam a megközelítéseket.

## Branch struktúra

A repóban jelenleg **három branch** fut párhuzamosan, mindegyik egy másik technológiai stack-et gyakorol:

### `nodejs`

Nyers Node.js gyakorlás, framework nélkül (vagy minimális eszközökkel) — a cél, hogy a mögöttes alapokat (HTTP, routing, middleware logika) framework absztrakciók nélkül is átlássam.

### `nestjs`

NestJS-es gyakorlás — modulok, controllerek, service-ek, dependency injection (IoC konténer), DTO-k és validáció. Itt épül egy CRUD API (jelenleg Tasks CRUD), amit a Spring Boot-os hátteremhez hasonlítva tanulok — sok fogalom (IoC, moduláris felépítés, decorator-ök) ismerős párhuzamokat mutat a Spring-es világból.

### `spring-boot`

Spring Boot-os gyakorlás **Udemy kurzus alapján** halad — a kurzus leckéit követve épülnek fel a projektek/feature-ök ezen a brenchen, réteges architektúra (controller–service–repository), JPA/Hibernate és a hozzá tartozó best practice-ek gyakorlásával.

## Váltás a branchek között

```bash
# Aktuális branchek listázása
git branch -a

# Váltás egy adott branchre
git checkout nodejs
git checkout nestjs
git checkout spring-boot

# Friss branch lehúzása, ha még nincs helyben
git fetch origin
git checkout -b spring-boot origin/spring-boot
```

Mivel a branchek egymástól független gyakorlási irányokat képviselnek (nem lesznek egymásba mergelve), érdemes mindig `git status`-szal ellenőrizni, hogy tiszta working directory-ból váltasz-e branch-et.

## Cél

A repó nem egy éles projekt, hanem egy **gyakorlóterep**: minden branch egy-egy technológiai réteg vagy framework mélyebb megértését szolgálja, hogy magabiztosabban tudjak választani és dolgozni ezek között valós projekteken (pl. a NestJS-es és Spring Boot-os tapasztalat közvetlenül hasznosul a saját SaaS projektjeimben is).
