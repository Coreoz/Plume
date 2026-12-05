Plume 6 modernizes the Java dependency stack of the Plume ecosystem. It is a major release because several dependencies shared by all Plume modules are upgraded to a new major version that carries breaking changes: OkHttp 4 -> 5 (with the `okhttp` -> `okhttp-jvm` artifact rename), JUnit 5 -> 6, Simple Java Mail 8 -> 9, Flyway 10 -> 13, HikariCP 6 -> 7, Logback 1.5 -> 1.6, Jackson 2.18 -> 2.22, Jersey 3 -> 4 (Jakarta EE 11) and the Querydsl fork (`com.querydsl` -> `io.github.openfeign.querydsl`).

The Plume source code itself is barely impacted by this release: most of the migration work is located in the `pom.xml` files and in the application code that calls the upgraded libraries directly (mail building, HTTP client, database migrations, logging configuration). On most projects, the migration should not take more than 1 hour of work. If there is an upgrade issue, please [reach out](https://github.com/Coreoz/Plume/discussions).

The upgrade must be performed with Plume, Plume Admin and Plume File versions aligned through the [`plume-dependencies`](https://github.com/Coreoz/Plume-dependencies) BOM.

After the migration, a full testing phase should be performed, although the main regression risks associated with this upgrade are:
- Mail sending, if the application builds e-mails: the Simple Java Mail recipient API has been replaced.
- HTTP calls, if the application uses OkHttp or Retrofit: the artifact has been renamed and OkHttp 5 changes some public APIs.
- Database migrations and connection pool configuration (Flyway and HikariCP).
- Logging configuration, if the application customizes Logback appenders or layouts.
- Querydsl code generation, if the project keeps its own `QuerydslGenerator` (the generator API of the fork changed).

Changelog
-------------
- Dependencies upgrade (see [Dependency versions](#dependency-versions))
- OkHttp 4 -> 5: the Maven artifact is renamed `okhttp` -> `okhttp-jvm`
- JUnit 5 -> 6
- Simple Java Mail 8 -> 9: the recipient API is replaced by `RecipientBuilder` / `withRecipients`
- Flyway 10 -> 13
- HikariCP 6 -> 7
- Logback 1.5 -> 1.6
- Jackson 2.18 -> 2.22
- Jersey 3 -> 4 (Jakarta EE 11): `jakarta.ws.rs` 4.0, hk2 4.0.3 and Grizzly 4.1.0
- Querydsl: migration to the maintained OpenFeign fork (`io.github.openfeign.querydsl`, 7.7)
- Plume Admin: jbcrypt is replaced by `at.favre.lib:bcrypt` (`0.10.2`), existing hashes remain valid
- Plume Admin: JJWT 0.12 -> 0.13 and OkHttp 4 -> 5
- Removal of `GuiceJacksonWithMetricsModule`, use `GuiceJacksonModule` instead
- Removal of `TimeProvider` / `SystemTimeProvider` (plume-services), use `java.time.Clock` instead

Dependency versions
-------------------
These versions are managed by the Plume BOM, so they should not be set in a project `pom.xml`.

| Dependency | Plume 5 | Plume 6 |
| --- | --- | --- |
| com.google.inject:guice | 7.0.0 | 7.0.0 |
| com.google.dagger:dagger | 2.52 | 2.60.1 |
| com.google.guava:guava | 33.3.1-jre | 33.7.2-jre |
| org.projectlombok:lombok | 1.18.34 | 1.18.48 |
| ch.qos.logback:logback-classic | 1.5.10 | 1.6.5 |
| org.slf4j:slf4j-api | 2.0.16 | 2.0.16 |
| com.typesafe:config | 1.4.3 | 1.4.9 |
| org.simplejavamail:simple-java-mail | 8.12.2 | 9.3.5 |
| com.zaxxer:HikariCP | 6.0.0 | 7.1.0 |
| io.github.openfeign.querydsl:querydsl-sql | 5.1.0 | 7.7 (fork OpenFeign) |
| org.flywaydb:flyway-core | 10.19.0 | 13.10.3 |
| com.h2database:h2 | 2.3.232 | 2.5.252 |
| jackson (databind, core, jsr310) | 2.18.0 | 2.22.3 |
| com.fasterxml.jackson.core:jackson-annotations | 2.18.0 | 2.22 |
| jersey (org.glassfish.jersey.*) | 3.0.17 | 4.0.3 |
| io.swagger.core.v3:swagger-* | 2.2.23 | 2.2.55 |
| org.glassfish.hk2:guice-bridge | 3.1.1 | 4.0.3 |
| commons-validator:commons-validator | 1.9.0 | 1.11.0 |
| io.dropwizard.metrics:metrics-* | 4.2.28 | 4.2.40 |
| io.github.classgraph:classgraph | 4.8.177 | 4.8.177 (pinned, see below) |
| org.apache.maven:maven-model | 3.9.9 | 3.10.0 |
| com.pivovarit:throwing-function | 1.5.1 | 1.6.1 |
| org.junit.jupiter:junit-jupiter | 5.11.3 | 6.1.3 |
| org.assertj:assertj-core | 3.26.3 | 3.27.7 |
| org.mockito:mockito-core | 5.14.2 | 5.24.0 |
| com.squareup.okhttp3:okhttp | 4.12.0 | 5.5.0 (`okhttp-jvm`) |
| io.jsonwebtoken:jjwt-* (Plume Admin) | 0.12.6 | 0.13.0 |
| org.glassfish.grizzly:grizzly-* | 4.0.2 | 4.1.0 |
| org.webjars:swagger-ui | 5.17.14 | 5.33.2 |
| org.javassist:javassist | 3.30.2-GA | 3.33.0-GA |
| com.fasterxml.jackson.dataformat:jackson-dataformat-yaml | 2.22.1 | 2.22.3 |
| at.favre.lib:bcrypt (Plume Admin) | jbcrypt 0.4.3 | 0.10.2 |
| com.coreoz:wisp | 2.5.0 | 2.6.0 |

Other dependencies are unchanged: `guice-junit` 1.0.1, `cron` 1.6.2 and `login-time-attack-protector` 1.0.0.

`classgraph` is deliberately **kept at `4.8.177`**: `swagger-core` (`swagger-jaxrs2-jakarta`) still calls `ClassGraph.enableAllInfo()`, which was removed in classgraph 5. Mounting classgraph 5 breaks the `/api/swagger` endpoint at runtime.

Upgrade instructions from 5.x to 6.x
-------------------------------------
These instructions are meant to be followed one step after the other.

### Java version
Plume 6 requires at least Java 17, as Plume 5 did. Java 17 is the baseline of JUnit 6 and the minimum version required by several upgraded libraries (HikariCP 7, Logback 1.6). Java 21 is also supported.

### Plume and BOM versions
Reference the new Plume version and import the new `plume-dependencies` BOM. For example, replace:

```xml
<plume-dependencies.version>5.1.0</plume-dependencies.version>
```

by:

```xml
<plume-dependencies.version>6.0.0</plume-dependencies.version>
```

The BOM aligns Plume, Plume Admin and Plume File on their Plume 6 compatible versions. The versions of these modules must therefore not be overridden in the project `pom.xml`.

### OkHttp 4 -> 5: the artifact is renamed `okhttp-jvm`
Since OkHttp 5, the library is published as separate JVM and Android artifacts. Maven does not read Gradle module metadata, so the JVM artifact must be referenced explicitly:

```xml
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp-jvm</artifactId>
</dependency>
```

- Replace every `com.squareup.okhttp3:okhttp` dependency by `com.squareup.okhttp3:okhttp-jvm`.
- The old `okhttp` artifact must not remain on the classpath next to `okhttp-jvm`: Maven treats them as two distinct artifacts, and both contain the `okhttp3` classes, which leads to class loading conflicts at runtime.
- The `logging-interceptor` artifact keeps its coordinates.

If Retrofit is used, note that Retrofit 3.0.0 still depends on `com.squareup.okhttp3:okhttp:4.12.0`. This dependency must be excluded so that only the `okhttp-jvm` version managed by the BOM remains:

```xml
<dependency>
    <groupId>com.squareup.retrofit2</groupId>
    <artifactId>retrofit</artifactId>
    <version>3.0.0</version>
    <exclusions>
        <exclusion>
            <groupId>com.squareup.okhttp3</groupId>
            <artifactId>okhttp</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

OkHttp 5 also carries breaking changes on its public API: `AddressPolicy`, `AsyncDns` and `ConnectionListener` have been removed, and gzip is now configured on `Request.Builder` instead of `RequestBody`. See the [OkHttp changelog](https://square.github.io/okhttp/changelogs/changelog/) and the [OpenRewrite migration recipe](https://docs.openrewrite.org/recipes/okhttp/upgradeokhttp5).

The Plume `AsyncOkHttp` helper (plume-web-jersey) and the Plume Admin `OkHttpLoggerInterceptor` (plume-admin-api-log) are provided by Plume: applications using them only need the dependency rename.

### JUnit 5 -> 6
JUnit 6 requires Java 17 (already the case) and Maven Surefire 3.0.0 or later.

- All JUnit Platform, Jupiter and Vintage modules now share the same version number. `junit-jupiter` remains the entry point, and it is managed by the Plume BOM (through `plume-test`).
- Follow the [Upgrading to JUnit 6.0 guide](https://github.com/junit-team/junit-framework/wiki/Upgrading-to-JUnit-6.0). Only APIs that had been deprecated for more than two years have been removed.
- Removed modules: `junit-platform-runner`, `junit-platform-jfr` and `junit-platform-suite-commons`.
- JRE-related conditional annotations: values below Java 17 (`JRE.JAVA_8` to `JRE.JAVA_16`) are deprecated, and `@EnabledForJreRange(minVersion = 17)` is now redundant and should be removed.
- Jupiter extension authors: `ExtensionContext.Store.getOrComputeIfAbsent(...)` is deprecated in favour of `computeIfAbsent(...)`.
- JUnit 4 tests running through the Vintage engine are still supported, but the Vintage engine is deprecated.

### Simple Java Mail 8 -> 9
The recipient methods (`.to()`, `.cc()`, `.bcc()`, …) have been removed. Recipients must now be built explicitly and added with `withRecipients(...)`:

```java
Email email = EmailBuilder.startingBlank()
    .from("me@example.com")
    .withRecipients(new RecipientBuilder()
        .withAddress("alice@example.com")
        .withType(Message.RecipientType.TO)
        .build())
    .withSubject("Plume")
    .withPlainText("Hello")
    .buildEmail();
```

Other behavior changes (generated attachment Content-ID, `Content-Type` filename, cluster pool defaults, async mailer defaults, Outlook conversion) are described in the [Simple Java Mail 9.0 migration notes](https://www.simplejavamail.org/migration-notes-9.0.0.html). If the application was on an older version, also review the [9.2 migration notes](https://www.simplejavamail.org/migration-notes.html).

The `plume-mail` module and its configuration are not impacted: only the code that builds e-mails must be updated.

### Flyway 10 -> 13
Flyway is upgraded to version 13. The `flyway-core` module and the database-specific module (for example `flyway-mysql`, `flyway-database-postgresql`, `flyway-sqlserver` or `flyway-database-oracle`) must have exactly the same version: this is managed by the Plume BOM, so no version should be set in the project `pom.xml`:

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>
```

Breaking changes since Flyway 10:
- The `initSQL` parameter has been removed: move its content into a `afterConnect.sql` callback.
- The `createSchema` callback has been renamed `beforeCreateSchema` (rename `createSchema.sql` to `beforeCreateSchema.sql`).

See the [Flyway engine release notes](https://documentation.red-gate.com/fd/release-notes-for-flyway-engine-179732572.html) for the complete list of changes between Flyway 10 and 13.

### Jackson 2.18 -> 2.22
Jackson is upgraded to 2.22. Since `jackson-annotations` no longer receives patch releases, it is versioned `2.22` while the rest of the Jackson family is `2.22.3`: this is handled by the Plume BOM.

No code migration is expected. If the application manipulates Jackson internals or relies on specific serialization behaviors, review the [Jackson 2.22 release notes](https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.22).

### Jersey 3 -> 4 (Jakarta EE 11)
Jersey is upgraded from 3.1 to 4.0.3, which moves Plume to Jakarta EE 11. This is a **breaking change for consumers that use the Jersey / Jakarta REST APIs directly**.

- **Java 17 is required** (it is already the Plume 6 baseline; Jersey 4 compiles with `release=17`).
- **Jakarta REST 3.1 -> 4.0**: the `jakarta.ws.rs` API is now `4.0`. The `jakarta.ws.rs.*` packages are unchanged, but the API level follows Jakarta EE 11: check any direct usage of the JAX-RS API.
- **hk2 4.0.3**: the injection implementation is aligned on a single version (Jersey 3 mixed hk2 3.x and 4.x on the classpath).
- **Grizzly 4.1.0** is pulled by Jersey 4. Grizzly 5.0.3 is **not** used: it is only available in Jersey 5, which is still a milestone.
- **Swagger UI webjar path**: the `swagger-ui` version managed by the BOM is now `5.33.2`, and the path of the webjar is hard-coded in the Swagger page (`src/main/resources/statics/index.html`). If the project copied this page, replace `webjars/swagger-ui/5.17.14/…` by `webjars/swagger-ui/5.33.2/…` (3 references: `swagger-ui-bundle.js`, `swagger-ui-standalone-preset.js` and `swagger-ui.css`).
- **Generated projects**: the archetype now targets Java 25 and declares the unshaded `guice` artifact (classifier `classes`) together with `org.ow2.asm:asm` (`9.11`), required for Guice to handle Java 25 bytecode.

Regression risks to check after the migration:
- the Swagger page and the `/api/swagger` endpoint (`swagger-jaxrs2-jakarta` is produced by the Eclipse Transformer and targets an older Jakarta REST API);
- the runtime behaviour of the Grizzly HTTP container (startup, endpoints);
- any custom Jersey `Feature`, `ContainerRequestFilter`, `ExceptionMapper` or `ParamConverterProvider`.

### Querydsl: migration to the OpenFeign fork
Querydsl is now provided by the maintained fork [`io.github.openfeign.querydsl`](https://github.com/OpenFeign/querydsl) (version `7.7`), replacing the dormant `com.querydsl` (last release 5.1.0, January 2024).

- **Only the Maven coordinates change**: the `com.querydsl.*` packages and the runtime API are unchanged, so no source change is required for the code that *uses* Querydsl (`SQLQuery`, `RelationalPathBase`, the generated `Q*` classes…). `plume-db-querydsl` and `plume-db-querydsl-codegen` bring the fork through the BOM.
- **If the project declares Querydsl explicitly**, replace the groupId:
  ```xml
  <dependency>
      <groupId>io.github.openfeign.querydsl</groupId>
      <artifactId>querydsl-sql</artifactId>
  </dependency>
  ```
- **The code generator API changed.** If the project keeps its own `QuerydslGenerator` (the class generated by the Plume archetype), it must be updated:
  - `MetaDataExporter` no longer has fluent setters: build a `MetadataExporterConfigImpl` and pass it to `new MetaDataExporter(config)` (`setConfiguration(...)` is still available);
  - `setNamingStrategy(...)` / `setBeanSerializer(...)` become `setNamingStrategyClass(Class)` / `setBeanSerializerClass(Class)`: the anonymous implementations must become **named classes** (with a no-argument constructor);
  - `setExportBeans(true)` and `setBeanPrintSupertype(true)` must now be set explicitly (the fork defaults both to `false`);
  - the JSR 310 types were renamed: `JSR310InstantType` → `InstantType`, `JSR310LocalDateType` → `LocalDateType`, `JSR310LocalTimeType` → `LocalTimeType`, `JSR310LocalDateTimeType` → `LocalDateTimeType`, `JSR310ZonedDateTimeType` → `ZonedDateTimeType` (same for `OffsetDateTimeType` / `OffsetTimeType`);
  - `plume-db-querydsl-codegen`'s `IdBeanSerializer` can be used directly as the bean serializer class: it enables the Jackson annotations by default.
- **The generated code changes.** The fork's templates add `@SuppressWarnings("this-escape")` and a `StringTemplate` import, order the property annotations differently, and use `jakarta.annotation.Generated`. Regenerating the `Q*` and bean classes therefore produces a diff to review and commit.

### Logback 1.5 -> 1.6
Logback 1.6 is a drop-in replacement for 1.5, but it removes members (variables, methods and classes) that had been deprecated for a long time. Logback 1.6 requires Java 11 at runtime.

- Review the `logback.xml` configuration and any custom appender, layout or converter. The list of removed members is published in `release_1.6.0.txt` of the [Logback 1.6.0 release](https://github.com/qos-ch/logback/releases/tag/v_1.6.0).
- See the [Logback news](https://logback.qos.ch/news.html) for the complete changelog.

### HikariCP 6 -> 7
HikariCP 7 requires Java 11 (Plume 6 requires Java 17). Changes between version 6 and 7 are limited (metrics registry reflection fix, `HikariCredentialsProvider` support, pool filling interruption handling). No configuration migration is expected.

### Plume Admin
Plume Admin follows the same dependency upgrades as Plume:

- **JJWT 0.12 -> 0.13**: this release only makes a previously private constructor public, so it is a drop-in upgrade. If JJWT is manipulated directly, see the [JJWT changelog](https://github.com/jwtk/jjwt/blob/master/CHANGELOG.md).
- **OkHttp 4 -> 5**: see [OkHttp 4 -> 5](#okhttp-4---5-the-artifact-is-renamed-okhttp-jvm). Note that the `plume-admin-api-log` module relies on OkHttp, so the artifact rename also applies to the HTTP clients configured with `RetrofitHelperLogApi`.
- **jbcrypt -> `at.favre.lib:bcrypt` 0.10.2**: the password hashing library has been replaced by a maintained equivalent. The `HashService` API is unchanged and the produced hashes stay compatible (`$2a$`), so existing passwords remain valid. If the project relied on the transitive `de.svenkubiak:jBCrypt` artifact, declare `at.favre.lib:bcrypt` explicitly.

Use the Plume Admin version aligned by the `plume-dependencies` BOM.

### Plume File
Plume File is aligned by the `plume-dependencies` BOM and does not require any specific migration for this release.

### `TimeProvider` and `SystemTimeProvider` removed from `plume-services`
The `com.coreoz.plume.services.time.TimeProvider` and `com.coreoz.plume.services.time.SystemTimeProvider` types have been **removed** from `plume-services` (they were already deprecated since Plume 5). The `Clock` remains the single time source of the framework: it is still exposed by `ClockProvider` and can be replaced in tests by `MockedClock` from `plume-test` (bind `Clock.class` to `MockedClock`).

Replace the removed abstraction by the standard `java.time.Clock`:

| Removed API | Replacement |
| --- | --- |
| `timeProvider.currentTime()` | `clock.millis()` |
| `timeProvider.currentInstant()` | `clock.instant()` |
| `timeProvider.currentLocalDate()` | `LocalDate.now(clock)` |
| `timeProvider.currentDateTime()` | `LocalDateTime.now(clock)` |

The Guice and Dagger bindings for the removed types are gone as well: only the `Clock` binding is kept.

This also applies to `plume-scheduler`: the `PlumeTimeProvider` adapter (which wrapped the injected `Clock` into a Wisp `TimeProvider`) has been removed, and the scheduler is now configured directly with the injected `Clock`.

On the Wisp side, the BOM now references `wisp` 2.6.0. `SchedulerConfig` is configured with a `java.time.Clock` (`SchedulerConfig.builder().clock(...)`), and the Wisp `com.coreoz.wisp.time.TimeProvider` / `SystemTimeProvider` types are deprecated, with their removal planned in Wisp 3.0.0. For binary compatibility with Wisp 2.x, `builder().timeProvider(...)` and `getTimeProvider()` remain available: the provided `TimeProvider` is adapted to a `Clock` (the scheduler itself only reads the `Clock`).

### Removed and deprecated Plume APIs
- `GuiceJacksonWithMetricsModule` (plume-web-jersey-monitoring) has been removed. Replace it by `GuiceJacksonModule` in the application Guice modules. The project archetype already installs `GuiceJacksonModule`.
- `TimeProvider` and `SystemTimeProvider` (plume-services) have been **removed**: use the standard `java.time.Clock` instead (see [TimeProvider and SystemTimeProvider removed from plume-services](#timeprovider-and-systemtimesprovider-removed-from-plume-services)).

### Post-migration validation
After the migration, a full testing phase should be performed, in particular:
- Build and run the whole test suite, including integration tests that rely on Flyway through `plume-db-test`.
- Exercise the mail sending path, if the application builds e-mails.
- Exercise the HTTP client paths (OkHttp and, if used, Retrofit), including file upload and download.
- Verify the logging configuration and, if used, the monitoring endpoints (`plume-web-jersey-monitoring`).
- Regenerate the Querydsl classes with the updated generator and review the diff (see [Querydsl](#querydsl-migration-to-the-openfeign-fork)).
