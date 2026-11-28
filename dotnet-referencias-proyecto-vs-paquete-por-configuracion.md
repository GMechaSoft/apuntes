# Referencias que cambian entre proyecto y paquete según la configuración (.NET / MSBuild)

Apunte sacado de `finance-app-with-sdk` (finance-app + Clean.Sdk), 2026-11-28.
La rama `main` de `finance-app` conserva el esquema original; la rama `refactor/inline-sdk` lo eliminó al mover el código del SDK dentro de los proyectos `Finance.*`.

## 1. Qué problema intentaba resolver

Una aplicación (`Finance.*`) dependía de una librería propia (`Clean.Sdk.*`) que vive en **otro repositorio**. Se querían dos formas de trabajar:

- **Normal / CI / producción**: consumir el SDK como **paquete NuGet** (versión publicada).
- **Desarrollo del SDK a la vez que la app** ("depurar con el core"): consumir el SDK como **referencia de proyecto**, para poder poner breakpoints, editar el SDK y ver el cambio sin empaquetar.

La solución fue usar la **configuración de compilación** (`$(Configuration)`) como interruptor.

## 2. Cómo estaba montado

### 2.1 Lado consumidor (cada `.csproj` de Finance que usaba el SDK)

Cada proyecto declaraba una configuración extra y un bloque `<Choose>`:

```xml
<PropertyGroup>
  <Configurations>Debug;Release;Beta;DebugWithCore</Configurations>
</PropertyGroup>

<Choose>
  <When Condition="'$(Configuration)' == 'Release'">
    <ItemGroup>
      <PackageReference Include="Clean.Sdk.Domain" Version="*" />      <!-- última estable -->
    </ItemGroup>
  </When>
  <When Condition="'$(Configuration)' == 'Beta'">
    <ItemGroup>
      <PackageReference Include="Clean.Sdk.Domain" Version="*-*" />    <!-- última, incluida prerelease -->
    </ItemGroup>
  </When>
  <When Condition="'$(Configuration)' == 'DebugWithCore'">
    <ItemGroup>
      <ProjectReference Include="..\..\..\Clean.Sdk\Clean.Sdk.Domain\Clean.Sdk.Domain.csproj" />
    </ItemGroup>
  </When>
  <Otherwise>                                                          <!-- Debug normal -->
    <ItemGroup>
      <PackageReference Include="Clean.Sdk.Domain" Version="*" />
    </ItemGroup>
  </Otherwise>
</Choose>
```

| Configuración | Tipo de referencia | Versión |
|---|---|---|
| `Debug` | Paquete | `*` (última estable) |
| `Release` | Paquete | `*` |
| `Beta` | Paquete | `*-*` (acepta prerelease) |
| `DebugWithCore` | **Proyecto** | código fuente del repo hermano |

Además había un `nuget.config` con un feed local:

```xml
<add key="LocalFeed" value="/home/gmechasoft/.nuget/local-packages" />
```

### 2.2 Solución unificada (repo raíz)

`finance-app-with-sdk.slnx` cargaba los proyectos de **ambos** repos. Como el SDK no tiene configuración `DebugWithCore`, la solución la **mapeaba** a `Debug` en los proyectos del SDK:

```xml
<Configurations>
  <BuildType Name="Beta" /><BuildType Name="Debug" />
  <BuildType Name="DebugWithCore" /><BuildType Name="Release" />
</Configurations>
<Project Path="Clean.Sdk/src/Clean.Sdk.Domain/Clean.Sdk.Domain.csproj">
  <BuildType Solution="DebugWithCore|*" Project="Debug" />
</Project>
```

(En `.sln` clásico es lo mismo: `{GUID}.DebugWithCore|Any CPU.ActiveCfg = Debug|Any CPU`.)

### 2.3 Lado productor (Clean.Sdk)

- Configuraciones `Debug;Beta;Release`.
- Versión por configuración: `Beta` → `26.7.26-beta`, resto → `1.0.0`.
- En todo lo que no es `Debug`: `GeneratePackageOnBuild=True` y targets propios que crean `~/.nuget/local-packages`, registran la fuente `LocalFeed` (`dotnet nuget add source`) y hacen `dotnet nuget push` del `.nupkg` tras `Pack`.
- Dentro del propio SDK, `Directory.Build.targets` aplicaba el **mismo truco entre sus proyectos**, pero de forma centralizada:

```xml
<!-- No Debug: versión flotante para los paquetes internos (compatible con CPM) -->
<ItemGroup Condition="'$(Configuration)' != 'Debug'">
  <PackageReference Update="Clean.Sdk.Domain" VersionOverride="$(CleanSdkInternalVersion)" />
</ItemGroup>

<!-- Debug: quita el PackageReference y pone el ProjectReference, solo si estaba declarado -->
<ItemGroup Condition="'$(Configuration)' == 'Debug'">
  <ProjectReference Include="$(MSBuildThisFileDirectory)src\Clean.Sdk.Domain\Clean.Sdk.Domain.csproj"
                    Condition="@(PackageReference->AnyHaveMetadataValue('Identity', 'Clean.Sdk.Domain'))" />
  <PackageReference Remove="Clean.Sdk.Domain"
                    Condition="@(PackageReference->AnyHaveMetadataValue('Identity', 'Clean.Sdk.Domain'))" />
</ItemGroup>
```

Esta segunda variante es mejor que la del consumidor: el `.csproj` solo declara `PackageReference` y el cambio vive en **un único archivo**.

### 2.4 Herramientas alrededor

- `.vscode/tasks.json`:
  - **DebugWithCore**: `dotnet clean` y luego `dotnet build Unified.Finance.sln /p:Configuration=DebugWithCore`.
  - **Beta**: `clean`, luego `Clean.Sdk/build.sh -c Beta`, que empaqueta y publica al feed local, y por último compila la app en `Beta`.
- `build.ps1` / `build.sh` en la raíz: compilan proyecto por proyecto en orden de dependencia (primero el SDK, luego Finance). El orden es necesario en `Beta`/`Release`, porque la app necesita el paquete ya publicado en el feed.

## 3. Anomalías encontradas

1. **Rutas relativas frágiles entre repos.** `..\..\..\Clean.Sdk\Clean.Sdk.Domain\...` asume una estructura de carpetas concreta. Cuando el SDK movió sus proyectos a `src/`, la referencia de `DebugWithCore` quedó rota sin que nada avisara (solo falla al elegir esa configuración).
2. **Lógica duplicada en cada `.csproj`.** Cinco bloques `<Choose>` casi iguales. Añadir un paquete del SDK o cambiar la ruta implica tocarlos todos.
3. **`Debug` normal dependía del feed.** Como `Otherwise` usaba paquete, un clon limpio sin `~/.nuget/local-packages` poblado no compila ni siquiera en Debug.
4. **Versiones flotantes (`*`, `*-*`) no reproducibles.** Dos máquinas pueden resolver versiones distintas.
5. **Versión fija en Release (`1.0.0`) con caché de NuGet.** Cada Release empaquetaba **la misma versión**. NuGet cachea por id+versión en `~/.nuget/packages`, así que el consumidor seguía usando el paquete viejo hasta borrar la caché (`dotnet nuget locals all --clear`).
6. **La restauración no es por configuración.** `obj/project.assets.json` es uno solo. Si se cambia de `Debug` a `DebugWithCore` en el IDE sin restaurar, el grafo de dependencias no coincide. Por eso las tareas hacían `clean` antes de compilar. Siempre restaurar (`dotnet restore -p:Configuration=X`) al cambiar.
7. **Configuración "fantasma" en la solución.** `DebugWithCore` solo existía en la app. Hacía falta el mapeo `Solution="DebugWithCore|*" Project="Debug"`; sin él, el SDK no se compila o falla la carga.
8. **Rutas de máquina en el repo.** El `nuget.config` del consumidor tenía `/home/gmechasoft/...` (Linux) y el del SDK `%USERPROFILE%` (Windows). Cada entorno necesitaba editar el archivo a mano.
9. **Scripts desactualizados.** Los `build.*` apuntaban a `Clean.Sdk.Application` (ya no existía) y a `finance-dotnet-webapi/` (carpeta renombrada). Las tareas apuntaban a `Unified.Finance.sln` (ya no existía).
10. **CPM.** Con `ManagePackageVersionsCentrally=true`, poner `Version=` en el `PackageReference` da el error NU1008. Hay que usar `VersionOverride` (como hacía el SDK) o declarar el paquete en `Directory.Packages.props`.

## 4. Cómo detectarlo en otro proyecto

Buscar en `.csproj`, `.props` y `.targets`:

```bash
grep -rn "Choose\|'\$(Configuration)' ==\|VersionOverride\|ProjectReference.*\.\.\\\\\.\.\\\\\.\." --include=*.csproj --include=*.props --include=*.targets .
grep -rn "<Configurations>" --include=*.csproj .
grep -n "ActiveCfg\|BuildType Solution" *.sln *.slnx
```

Pistas:
- configuraciones personalizadas (`DebugWithCore`, `DebugLocal`, `Beta`…);
- `nuget.config` con feeds locales;
- soluciones que mapean una configuración a otra distinta por proyecto.

## 5. Recomendación para futuros proyectos

**Si de verdad hace falta alternar**, usar una **propiedad**, no una configuración, y centralizar en `Directory.Build.targets`:

Plantilla **probada** (.NET 8 SDK, 2026-11-28) en estos tres casos:
- con `-p:UseSdkSource=true` → usa el `ProjectReference`;
- con la propiedad pero sin el repo hermano → vuelve al paquete;
- sin la propiedad → paquete.

```xml
<!-- Directory.Build.props del consumidor -->
<Project>
  <PropertyGroup>
    <!-- Paquetes que se pueden sustituir por su código fuente -->
    <SdkPackages>Clean.Sdk.Domain;Clean.Sdk.Data;Clean.Sdk.Data.EfCore;Clean.Sdk.Infrastructure</SdkPackages>
    <SdkSourceRoot>$(MSBuildThisFileDirectory)..\Clean.Sdk\src\</SdkSourceRoot>
    <!-- UseSdkSource suele venir de -p: (propiedad GLOBAL: no se puede sobrescribir), por eso se deriva otra -->
    <_UsarFuenteSdk>false</_UsarFuenteSdk>
    <_UsarFuenteSdk Condition="'$(UseSdkSource)' == 'true' and Exists('$(SdkSourceRoot)')">true</_UsarFuenteSdk>
  </PropertyGroup>
</Project>
```

```xml
<!-- Directory.Build.targets del consumidor -->
<Project>
  <ItemGroup Condition="'$(_UsarFuenteSdk)' == 'true'">
    <!-- Intersección PackageReference ∩ SdkPackages: A − (A − B) -->
    <_SdkConocido Include="$(SdkPackages)" />
    <_NoSdk Include="@(PackageReference)" Exclude="@(_SdkConocido)" />
    <_SdkPkg Include="@(PackageReference)" Exclude="@(_NoSdk)" />
    <!-- Convención: <raíz>\<Id>\<Id>.csproj -->
    <ProjectReference Include="@(_SdkPkg->'$(SdkSourceRoot)%(Identity)\%(Identity).csproj')" />
    <PackageReference Remove="@(_SdkPkg)" />
  </ItemGroup>
</Project>
```

Trampas que salieron al probarla:
- **Metadatos en `Condition` fuera de un target no funcionan.** Algo como `Condition="...'%(Identity)'.StartsWith(...)"` en un `ItemGroup` de evaluación devuelve una lista vacía. Hay que filtrar con `Include`/`Exclude`, o con funciones de ítem como `WithMetadataValue` o `AnyHaveMetadataValue`.
- **Una propiedad pasada con `-p:` es global.** Reasignarla en `.props` no tiene efecto, así que el "fallback" debe ir en otra propiedad.

Uso: `dotnet build -p:UseSdkSource=true`, o `<UseSdkSource>true</UseSdkSource>` en un `Directory.Build.props.user` ignorado por git.

Ventajas:
- Debug y Release siguen siendo estándar.
- Los `.csproj` solo tienen `PackageReference`.
- Si falta el repo hermano, se vuelve solo al paquete.

Otras reglas:
- Versiones **exactas** en `Directory.Packages.props`. Para betas locales, sufijo único (`1.2.0-dev.20261128.1`), nunca reutilizar el mismo número.
- Feed local con ruta neutra: `nuget.config` con `%USERPROFILE%`/`$HOME` vía variable de entorno, o fuera del repo (`~/.nuget/NuGet/NuGet.Config`).
- Restaurar siempre al cambiar el modo (`dotnet restore -p:UseSdkSource=true`).

**Alternativas más simples** (normalmente mejores):
- **Si la librería solo la usa una app → integrarla en la app** (lo que se hizo aquí con `refactor/inline-sdk`).
- **Monorepo** con `ProjectReference` siempre, y el empaquetado solo en CI.
- Depurar el paquete con **SourceLink + símbolos** (`.snupkg`) en lugar de cambiar a referencia de proyecto.

## 6. Cómo se retiró en finance-app (checklist)

1. Copiar el código del SDK a los proyectos `Finance.*` y quitar los `<Choose>` y los `PackageReference Clean.Sdk.*`.
2. Quitar `DebugWithCore` de `<Configurations>`. Mantener `Beta` si se sigue usando.
3. Quitar los proyectos del SDK de la solución unificada (`dotnet sln <sln> remove ...`) y sus mapeos de configuración.
4. Borrar `nuget.config` con el feed local si ya no hay paquetes propios.
5. Pendiente: actualizar o borrar `build.ps1`, `build.sh` y `.vscode/tasks.json`. Borrar `DebugWithCore` de la solución raíz.
6. Verificar: `grep -rn "Clean.Sdk" --include=*.csproj --include=*.props --include=*.targets --include=*.cs`, y `dotnet build` + `dotnet test` de la solución.
