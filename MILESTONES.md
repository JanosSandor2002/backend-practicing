# NestJS Tanulási Journey

> Udemy kurzus alapján vezetett tanulási napló. Minden fejezet végén jelöld ki a checkboxokat, és írd a saját jegyzeteidet a ` Jegyzetek` blokkokba.

**Kezdés dátuma:** \***\*\_\_\_\_\*\***
**Kurzus neve/linkje:** \***\*\_\_\_\_\*\***
**Cél:** NestJS backend fejlesztés elsajátítása a két SaaS projekthez (raktárkészlet-kezelő + időpontfoglaló platform)

---

## Haladás összesítő

| Modul                            | Állapot | Befejezés dátuma |
| -------------------------------- | ------- | ---------------- |
| 1. Alapok & TypeScript refresher | [X]     | 2026.07.25       |
| 2. Controllers & Routing         | [ ]     |                  |
| 3. Providers & Services (DI)     | [ ]     |                  |
| 4. Modules architektúra          | [ ]     |                  |
| 5. Pipes & Validation            | [ ]     |                  |
| 6. Middleware                    | [ ]     |                  |
| 7. Guards & Authentikáció        | [ ]     |                  |
| 8. Interceptors                  | [ ]     |                  |
| 9. Exception Filters             | [ ]     |                  |
| 10. Adatbázis (TypeORM/Prisma)   | [ ]     |                  |
| 11. Relációk & Migrációk         | [ ]     |                  |
| 12. Authentikáció (Passport/JWT) | [ ]     |                  |
| 13. Authorization (RBAC)         | [ ]     |                  |
| 14. File Upload                  | [ ]     |                  |
| 15. Config & Environment         | [ ]     |                  |
| 16. Testing (Unit/E2E)           | [ ]     |                  |
| 17. WebSockets                   | [ ]     |                  |
| 18. Task Scheduling / Queues     | [ ]     |                  |
| 19. Caching                      | [ ]     |                  |
| 20. Deployment                   | [ ]     |                  |

---

## 1. Alapok & TypeScript Refresher

**Témák:**

- [ ] Node.js + Nest CLI telepítés (`npm i -g @nestjs/cli`)
- [ ] Projekt generálás (`nest new project-name`)
- [ ] Mappastruktúra megértése (`src/`, `main.ts`, `app.module.ts`)
- [ ] Decorators alapok (`@Injectable`, `@Controller`, stb.)
- [ ] TypeScript: interfaces, types, generics gyors ismétlés
- [ ] `tsconfig.json` beállítások

**Jegyzetek:**

```

```

---

## 2. Controllers & Routing

**Témák:**

- [ ] `@Controller()` decorator és route prefixek
- [ ] HTTP metódus decoratorok (`@Get`, `@Post`, `@Put`, `@Patch`, `@Delete`)
- [ ] Route paraméterek (`@Param`)
- [ ] Query stringek (`@Query`)
- [ ] Request body kezelése (`@Body`)
- [ ] `@Req` és `@Res` (mikor NE használd - Nest saját válaszkezelése)
- [ ] Status code-ok kezelése (`@HttpCode`)
- [ ] Headerek kezelése (`@Headers`)

**Jegyzetek:**

```

```

**Saját gyakorlás ötlet:** hozz létre egy `ProductsController`-t CRUD végpontokkal a raktárkészlet projekthez.

---

## 3. Providers & Services (Dependency Injection)

**Témák:**

- [ ] `@Injectable()` decorator
- [ ] Constructor-based DI
- [ ] Service réteg kialakítása (business logika elválasztása a controllertől)
- [ ] Provider scope-ok: `DEFAULT`, `REQUEST`, `TRANSIENT`
- [ ] Custom providers (`useValue`, `useClass`, `useFactory`)
- [ ] IoC container működésének megértése

**Jegyzetek:**

```

```

---

## 4. Modules Architektúra

**Témák:**

- [ ] `@Module()` decorator felépítése (`imports`, `controllers`, `providers`, `exports`)
- [ ] Feature modulok szervezése
- [ ] Shared modulok
- [ ] Global modulok (`@Global()`)
- [ ] Dynamic modulok (`forRoot`, `forRootAsync`, `forFeature`)
- [ ] Modulok közötti körkörös függőség kezelése (`forwardRef`)

**Jegyzetek:**

```

```

---

## 5. Pipes & Validation

**Témák:**

- [ ] Beépített pipe-ok (`ValidationPipe`, `ParseIntPipe`, `ParseUUIDPipe`)
- [ ] `class-validator` + `class-transformer` telepítés és használat
- [ ] DTO-k (Data Transfer Objects) kialakítása
- [ ] Globális `ValidationPipe` beállítás (`main.ts`)
- [ ] Egyedi (custom) pipe írása
- [ ] Whitelist / forbidNonWhitelisted opciók

**Jegyzetek:**

```

```

---

## 6. Middleware

**Témák:**

- [ ] Middleware függvény vs osztály (`NestMiddleware`)
- [ ] `configure()` metódus a modulban
- [ ] Middleware alkalmazása specifikus route-okra
- [ ] Logger middleware írása gyakorlásként

**Jegyzetek:**

```

```

---

## 7. Guards & Authentikáció alapok

**Témák:**

- [ ] `CanActivate` interface
- [ ] `@UseGuards()` decorator (controller/method szinten)
- [ ] Route védelem bejelentkezett userekhez
- [ ] `ExecutionContext` megértése
- [ ] Custom decoratorok (pl. `@CurrentUser()`)

**Jegyzetek:**

```

```

---

## 8. Interceptors

**Témák:**

- [ ] `NestInterceptor` interface
- [ ] Response transzformáció (`map` RxJS operátorral)
- [ ] Logging interceptor
- [ ] Timeout / caching interceptor
- [ ] `@UseInterceptors()`

**Jegyzetek:**

```

```

---

## 9. Exception Filters

**Témák:**

- [ ] Beépített `HttpException`
- [ ] Custom exception osztályok
- [ ] `@Catch()` decorator, `ExceptionFilter` interface
- [ ] Globális exception filter beállítása
- [ ] Egységes hibaválasz formátum kialakítása (fontos az API-idnál!)

**Jegyzetek:**

```

```

---

## 10. Adatbázis integráció (TypeORM vagy Prisma)

**Témák:**

- [ ] Melyiket választod: TypeORM vs Prisma (döntés + indoklás)
- [ ] `@nestjs/typeorm` vagy `@prisma/client` beállítása
- [ ] Entity-k / modellek definiálása
- [ ] Repository pattern (TypeORM) vagy PrismaService (Prisma)
- [ ] Connection beállítás (`.env` alapján, PostgreSQL ajánlott)
- [ ] Alap CRUD művelet adatbázisból

**Jegyzetek:**

```

```

---

## 11. Relációk & Migrációk

**Témák:**

- [ ] One-to-One, One-to-Many, Many-to-Many relációk
- [ ] Eager vs lazy loading
- [ ] Migrációk generálása és futtatása
- [ ] Seed adatok

**Jegyzetek:**

```

```

**Kapcsolódás a projektedhez:** itt tervezd meg a raktárkészlet (termék–készlet–megrendelés) és az időpontfoglaló (szolgáltatás–szolgáltató–foglalás) adatmodelleket.

---

## 12. Authentikáció (Passport + JWT)

**Témák:**

- [ ] `@nestjs/passport` + `passport-jwt` telepítés
- [ ] `AuthModule` felépítése
- [ ] Local strategy (email/jelszó login)
- [ ] JWT strategy (access token)
- [ ] Refresh token logika
- [ ] Jelszó hashelés (`bcrypt`)
- [ ] `AuthGuard('jwt')` használata

**Jegyzetek:**

```

```

---

## 13. Authorization (Role-Based Access Control)

**Témák:**

- [ ] Role enum kialakítása (pl. `ADMIN`, `MERCHANT`, `CUSTOMER`)
- [ ] Custom `@Roles()` decorator
- [ ] `RolesGuard` írása
- [ ] Metadata reflector használata (`Reflector`)

**Jegyzetek:**

```

```

---

## 14. File Upload

**Témák:**

- [ ] `@nestjs/platform-express` + `multer`
- [ ] `FileInterceptor` / `FilesInterceptor`
- [ ] Fájl validáció (típus, méret)
- [ ] Tárolás: helyi vs felhő (pl. S3-kompatibilis storage)

**Jegyzetek:**

```

```

---

## 15. Config & Environment kezelés

**Témák:**

- [ ] `@nestjs/config` beállítása
- [ ] `.env` fájlok kezelése (dev/prod)
- [ ] Konfiguráció validálása (Joi vagy class-validator séma)
- [ ] Namespace-elt config (pl. `database.config.ts`, `auth.config.ts`)

**Jegyzetek:**

```

```

---

## 16. Testing

**Témák:**

- [ ] Jest alapok Nest-ben
- [ ] Unit tesztek service-ekhez (mock repository/dependency)
- [ ] E2E tesztek (`supertest`)
- [ ] `Test.createTestingModule()`
- [ ] Test coverage ellenőrzése

**Jegyzetek:**

```

```

---

## 17. WebSockets (opcionális, ha a kurzus tartalmazza)

**Témák:**

- [ ] `@WebSocketGateway()`
- [ ] Socket.io integráció
- [ ] Real-time értesítések (pl. email notification platformhoz kapcsolódóan)

**Jegyzetek:**

```

```

---

## 18. Task Scheduling / Queues

**Témák:**

- [ ] `@nestjs/schedule` (cron jobok)
- [ ] `@nestjs/bull` + Redis (háttérfeladatok, pl. email küldés)
- [ ] Retry logika, job priority

**Jegyzetek:**

```

```

**Projekt kapcsolat:** ez pont az email notification rendszerhez kell (időzített/aszinkron email küldés).

---

## 19. Caching

**Témák:**

- [ ] `@nestjs/cache-manager`
- [ ] Redis cache store
- [ ] `@CacheKey()`, `@CacheTTL()`

**Jegyzetek:**

```

```

---

## 20. Deployment

**Témák:**

- [ ] Dockerfile írása NestJS appra
- [ ] `docker-compose` (app + PostgreSQL + Redis)
- [ ] Környezeti változók production-ben
- [ ] CI/CD alapok (GitHub Actions)
- [ ] Logging/monitoring production-ben

**Jegyzetek:**

```

```

---

## Fogalomtár / Cheat Sheet

> Ide gyűjtsd a kulcsfogalmakat saját szavaiddal, ahogy haladsz.

| Fogalom                                      | Saját magyarázat |
| -------------------------------------------- | ---------------- |
| Dependency Injection                         |                  |
| IoC Container                                |                  |
| Decorator                                    |                  |
| DTO                                          |                  |
| Guard vs Interceptor vs Middleware különbség |                  |
| Provider scope                               |                  |

---

## Gyakorlati projekt ötletek (a kurzus mellett)

- [ ] Mini "Task Management API" bővítése auth-tal és role-okkal
- [ ] Raktárkészlet-kezelő platform váz: `Product`, `Stock`, `Order` modulok
- [ ] Időpontfoglaló platform váz: `Service`, `Provider`, `Booking` modulok
- [ ] Email notification modul kipróbálása (queue + scheduled job)

---

## Végső checklist kurzus befejezése után

- [ ] Végigcsináltam egy teljes CRUD API-t adatbázissal
- [ ] Van működő JWT authentikációm
- [ ] Van role-based authorization
- [ ] Írtam legalább 5 unit tesztet
- [ ] Sikeresen Dockerizáltam egy Nest appot
- [ ] Alkalmaztam legalább egy tanultat a saját SaaS projektemben Mátéval

---

_Utolsó frissítés: \***\*\_\_\_\_\*\***_
