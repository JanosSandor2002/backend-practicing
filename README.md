# NestJS projekt – setup jegyzet

## 1. Projekt létrehozása

```bash
nest new projectname
```

Interaktívan kérdez egy csomagkezelőt (npm/yarn/pnpm) – ha nincs preferenciád, az `npm` a biztos választás.

## 2. TypeScript frissítése a VS Code beépített verziójára

A Nest CLI alapból `typescript@^5.7.3`-at telepít, de a VS Code (Nix csomagként telepítve) a saját, beépített TypeScript verzióját használja a szerkesztőben (nálunk ez 6.0.2 volt). Ha a kettő eltér, a szerkesztő és a parancssor **különböző eredményt** mutathat ugyanarra a kódra (pl. hiányzó Jest típusok csak az egyikben).

```bash
npm install typescript@6.0.2 --save-dev
```

Ellenőrzés a VS Code oldalán: `Ctrl+Shift+P` → `TypeScript: Select TypeScript Version` → válaszd a workspace verziót.

## 3. `tsconfig.json` – `types` mező

A TypeScript 6.0-tól a `types` mező alapból **üres tömbre** áll, ezért a Jest globálisok (`describe`, `it`, `expect`, `beforeEach`...) nem lesznek automatikusan felismerve, csak ha explicit felsorolod:

```json
{
  "compilerOptions": {
    "types": ["node", "jest"]
  }
}
```

Enélkül `Cannot find name 'describe'` hibát kapsz mind a szerkesztőben, mind `tsc`-vel fordítva.

## 4. `tsconfig.build.json` – `rootDir`

A TypeScript 6.0-tól a `rootDir`-t explicit meg kell adni, különben `TS5011` hibát kapsz build közben:

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "rootDir": "./src"
  },
  "exclude": ["node_modules", "test", "dist", "**/*spec.ts"]
}
```

## 5. Resource generálása (modul + controller + service + DTO-k + entity egyben)

```bash
nest g resource tasks
```

Kérdései:

- **"What transport layer do you use?"** → `REST API`
- **"Would you like to generate CRUD entry points?"** → `Yes`

`--no-spec` kapcsolóval a teszt fájlok generálása kihagyható:

```bash
nest g resource tasks --no-spec
```

---

## `nest-cli.json` – `deleteOutDir`

```json
{
  "compilerOptions": {
    "deleteOutDir": true
  }
}
```

| Érték   | Mit csinál                                                                   | Mikor javasolt                                                                                                                                                                                |
| ------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `true`  | Minden build előtt teljesen törli a `dist` mappát, utána írja vissza frissen | **Alapértelmezett, ajánlott.** Garantálja, hogy nem maradnak ott elavult/törölt fájlok a régi buildből.                                                                                       |
| `false` | Nem törli a `dist`-et, csak felülírja a módosult fájlokat                    | Csak akkor, ha a `true` + `incremental: true` kombináció versenyhelyzetet okoz (lásd lent) – ekkor kompromisszumként ideiglenesen kikapcsolható, de időnként kézzel törölni kell a `dist`-et. |

## `tsconfig.json` – `incremental`

```json
{
  "compilerOptions": {
    "incremental": true
  }
}
```

| Érték              | Mit csinál                                                                                                    | Mikor javasolt                                                                                                                                                                                                                                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `true`             | Egy `tsconfig.build.tsbuildinfo` cache fájlban megjegyzi, mely fájlok változtak, és csak azokat fordítja újra | **Nagy projekteknél** (több száz fájl) érdemi sebességnyereség. Kis projekteknél a nyereség elhanyagolható, viszont `deleteOutDir: true`-val együtt **versenyhelyzetet** okozhat: a `dist` törlődik, de a cache szerint "nincs mit újrafordítani", ezért a `dist` üresen marad → `Cannot find module dist/main` hiba. |
| `false` (kihagyva) | Minden build a nulláról fordít mindent                                                                        | **Kisebb/tanuló projekteknél ajánlott** – lassabb built nagy projektben, de nincs cache-eltérés miatti hibalehetőség.                                                                                                                                                                                                 |

**Gyakorlati szabály:** kis/közepes projektnél (mint egy tanuló NestJS API) hagyd az `incremental`-t kikapcsolva, és a `deleteOutDir`-t `true`-n — ez a "tiszta lap minden buildnél" megközelítés, kevesebb rejtett hibalehetőséggel. Csak akkor kapcsold be az `incremental`-t, ha a projekt már ténylegesen nagy, és a build idő zavaróan lassú.

Ha valaha "üres `dist`" vagy `Cannot find module dist/main` hibát látsz, első lépésként mindig ezt próbáld:

```bash
rm -rf dist tsconfig.build.tsbuildinfo
npm run build
```

---

## Alap npm parancsok

| Parancs               | Mit csinál                                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `npm run start`       | Lefordítja **és** elindítja az appot egyszer, watch mode nélkül. Módosításnál nem indul újra automatikusan.                      |
| `npm run start:dev`   | **Ezt használd fejlesztés közben.** Watch mode: minden mentésnél automatikusan újrafordít és újraindít.                          |
| `npm run start:debug` | Mint a `start:dev`, de debug portot is nyit, hogy VS Code-ból be tudj kötni egy debuggert és léptethess a kódban.                |
| `npm run start:prod`  | A már lefordított `dist/main.js`-t futtatja simán `node`-dal – ehhez előbb `build` kell. Production környezetben ezt használnád. |
| `npm run build`       | Lefordítja a TypeScript kódot a `dist` mappába, futtatás nélkül.                                                                 |
| `npm run format`      | Prettier-rel újraformázza a kódot.                                                                                               |
| `npm run lint`        | ESLint-tel átnézi és ahol tudja, javítja a hibákat.                                                                              |
| `npm run test`        | Lefuttatja a Jest unit teszteket.                                                                                                |
| `npm run test:watch`  | Unit tesztek watch módban.                                                                                                       |
| `npm run test:cov`    | Teszt lefedettségi (coverage) riportot generál.                                                                                  |
| `npm run test:e2e`    | End-to-end teszteket futtat.                                                                                                     |

## `nest generate` (`nest g`) séma-parancsok

| Parancs                     | Mit hoz létre                                        |
| --------------------------- | ---------------------------------------------------- |
| `nest g module <name>`      | Csak egy modult                                      |
| `nest g controller <name>`  | Csak egy controllert                                 |
| `nest g service <name>`     | Csak egy service-t                                   |
| `nest g resource <name>`    | Modul + controller + service + DTO-k + entity egyben |
| `nest g guard <name>`       | Guard (pl. authentikációhoz)                         |
| `nest g interceptor <name>` | Interceptor                                          |
| `nest g pipe <name>`        | Pipe (pl. validációhoz)                              |
| `nest g filter <name>`      | Exception filter (hibakezeléshez)                    |
| `nest g middleware <name>`  | Middleware                                           |

Hasznos kapcsolók: `--no-spec` (teszt fájl kihagyása), `--dry-run` (megmutatja mit hozna létre, anélkül hogy tényleg létrehozná).

## 6. Validáció – `class-validator` és `class-transformer`

```bash
npm install class-validator class-transformer --save
```

Ez a két csomag adja a NestJS beépített DTO-validációjának alapját, és jellemzően együtt kerülnek telepítésre:

- **`class-validator`**: dekorátorokat ad a DTO osztályok mezőihez (`@IsString()`, `@IsInt()`, `@IsEmail()`, `@MinLength()`, `@IsOptional()` stb.), amelyekkel deklaratívan írhatod le, milyen adat érkezhet be egy kérésben. A NestJS a `ValidationPipe` segítségével futásidőben ellenőrzi ezeket a szabályokat, mielőtt a kérés eljutna a controllerig.
- **`class-transformer`**: a nyers, tipizálatlan JSON payloadot (`plain object`) alakítja át a DTO osztály tényleges példányává (`class instance`), hogy a `class-validator` dekorátorai egyáltalán lefussanak rajta, illetve hogy a felesleges, DTO-ban nem szereplő mezők eltávolíthatók legyenek (`whitelist`).
  A kettő tehát egymásra épül: a `class-transformer` alakítja a bejövő adatot a megfelelő osztály-formára, a `class-validator` pedig ezen az osztály-példányon futtatja le a validációs szabályokat.

### 6.1 Globális `ValidationPipe` bekapcsolása

A `main.ts`-ben kell regisztrálni, hogy minden endpointra automatikusan érvényesüljön:

```typescript
// main.ts
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // a DTO-ban nem definiált mezőket eldobja
      forbidNonWhitelisted: true, // ha ismeretlen mező érkezik, hibát dob (nem csak csendben eldobja)
      transform: true, // automatikusan class-instance-szé alakítja a payloadot (class-transformer)
    }),
  );

  await app.listen(3000);
}
bootstrap();
```

| Opció                        | Mit csinál                                                                                                                              |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `whitelist: true`            | A DTO-n nem szereplő extra mezőket automatikusan kiszűri a bejövő objektumból.                                                          |
| `forbidNonWhitelisted: true` | `whitelist` mellett használva: ha a kérés olyan mezőt tartalmaz, ami nincs a DTO-ban, 400-as hibát dob, ahelyett hogy csendben eldobná. |
| `transform: true`            | A route handlerbe már a megfelelő típusra (pl. `number`, DTO-osztály) konvertált értékek érkeznek, nem csak nyers `string`/`object`.    |

### 6.2 Példa DTO-ban

```typescript
// create-task.dto.ts
import { IsString, IsNotEmpty, IsOptional, IsEnum } from 'class-validator';

export enum TaskStatus {
  OPEN = 'OPEN',
  IN_PROGRESS = 'IN_PROGRESS',
  DONE = 'DONE',
}

export class CreateTaskDto {
  @IsString()
  @IsNotEmpty()
  title: string;

  @IsString()
  @IsOptional()
  description?: string;

  @IsEnum(TaskStatus)
  @IsOptional()
  status?: TaskStatus;
}
```

Ha a `title` mező hiányzik vagy üres string, a `ValidationPipe` automatikusan 400 Bad Request választ ad, még mielőtt a kérés elérné a `TasksController`-t – tehát a controller/service kódban nem kell külön kézzel ellenőrizni ezeket az alapvető szabályokat.
