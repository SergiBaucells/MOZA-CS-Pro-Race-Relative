# Installation and channel mappings / Instalación y asignaciones

## English
1. Back up your existing SimHub and AZOM settings. Install SimHub, AZOM and benofficial2's plugin from the links in README; enable both plugins and restart SimHub.
2. Close MOZA Pit House completely (including the system tray) while using AZOM for dashboard telemetry. Do not change firmware or FFB for this installation.
3. In SimHub > Devices, select or add your MOZA CS Pro. Use AZOM's wheel files/dashboard upload feature to upload `CS_Pro_Race_Relative_Complete_AZOM.mzdash` and select the dashboard named `CS Pro - Race Relative Complete AZOM`. Enable wheel telemetry if necessary. See [AZOM's guide](https://giant.orth.cc/guides/wheel-files/).
4. Open Channel mappings for the selected dashboard. Apply the 13 mappings below; keep other channels at their defaults (unless you have an intentional custom configuration). For a property, use the pencil; for a formula use f(x) and choose NCalc or JavaScript as marked. Paste the JS body without the `js:` storage prefix into the JavaScript editor (not the setup/pre-expression box). Save each mapping. See [AZOM formula mapping docs](https://github.com/giantorth/AZOM/blob/main/docs/ncalc-channel-mapping.md).
5. The included JSON is a reference for the 13 mappings only, NOT an importable SimHub device profile or a replacement for the AZOM settings file. Never overwrite your settings with it.
6. In iRacing test speed and gear while moving, complete two valid timed laps, check relative gaps with nearby opponents, and verify TC/ABS/BB in the Ferrari and Overtake in the SF23. Other flags and states require the corresponding race conditions. If SimHub shows live values but the wheel does not, confirm the selected layout and telemetry, switch layouts, and restart SimHub with Pit House closed. Do not reset unrelated settings.
7. Some channel names (OvertakeActivationDistance, FrontARB, RearARB, TimeGapPlaceAhead/Behind) are deliberately reused to transport custom values. Do not change them to their conventional meanings for this layout. Timing channels BestLapTime and LastLapTime use AZOM defaults in the author's saved configuration. Check their live values if needed rather than adding speculative formulas. Save your own configuration once validated.

## Español
1. Haz una copia de seguridad de SimHub y AZOM. Instala SimHub, AZOM y el plugin de benofficial2 desde los enlaces del README; habilita ambos plugins y reinicia SimHub.
2. Cierra completamente MOZA Pit House (también en la bandeja del sistema) al utilizar AZOM para la telemetría de pantalla. No cambies firmware ni FFB para instalar este dashboard.
3. En SimHub > Devices selecciona o añade tu MOZA CS Pro. Usa la función de archivos/carga de dashboards de AZOM para cargar `CS_Pro_Race_Relative_Complete_AZOM.mzdash` y selecciona `CS Pro - Race Relative Complete AZOM`. Activa la telemetría del volante si es necesario. Consulta la [guía de AZOM](https://giant.orth.cc/guides/wheel-files/).
4. Abre Channel mappings del dashboard seleccionado. Aplica las 13 asignaciones de abajo y conserva los valores predeterminados en los demás canales (salvo configuraciones intencionadas). Para propiedades usa el lápiz; para fórmulas usa f(x) y elige NCalc o JavaScript según se indique. Pega el cuerpo de JS sin el prefijo de almacenamiento `js:` en el editor de JavaScript, no en el bloque de preparación. Guarda cada cambio. Consulta la [documentación de fórmulas de AZOM](https://github.com/giantorth/AZOM/blob/main/docs/ncalc-channel-mapping.md).
5. El JSON incluido es únicamente una referencia de las 13 asignaciones, NO un perfil importable de SimHub ni un reemplazo de los ajustes de AZOM. Nunca sobrescribas tu configuración con él.
6. En iRacing comprueba velocidad y marcha en movimiento, completa dos vueltas válidas cronometradas, verifica los relativos con rivales cerca y prueba TC/ABS/BB en el Ferrari y Overtake en el SF23. Las banderas y otros estados requieren las condiciones correspondientes. Si SimHub recibe los valores pero no se ven en el volante, comprueba el dashboard y la telemetría seleccionados, cambia de pantalla y reinicia SimHub con Pit House cerrado. No restablezcas otros ajustes.
7. Algunos canales (OvertakeActivationDistance, FrontARB, RearARB, TimeGapPlaceAhead/Behind) se reutilizan deliberadamente para transportar valores personalizados. No los cambies a su significado convencional para este diseño. BestLapTime y LastLapTime utilizan las asignaciones predeterminadas de AZOM en la configuración guardada del autor. Si es necesario, comprueba sus valores en directo antes de añadir fórmulas. Guarda tu configuración cuando esté validada.

## Exact mappings / Asignaciones exactas
The channel IDs below have the prefix `v1/gameData/` in AZOM. / Los identificadores de abajo tienen el prefijo `v1/gameData/` en AZOM.

### OvertakeActive — Property / Propiedad

```text
DataCorePlugin.GameRawData.Telemetry.PlayerP2P_Status
```

### TimeGapCarAhead — NCalc

```text
if([benofficial2.Relative.Ahead00.RowVisible],abs([benofficial2.Relative.Ahead00.GapToPlayer]),0)
```

### TimeGapCarBehind — NCalc

```text
if([benofficial2.Relative.Behind00.RowVisible],abs([benofficial2.Relative.Behind00.GapToPlayer]),0)
```

### RedFlag — Property / Propiedad

```text
DataCorePlugin.GameData.Flag_Red
```

### WaterTempWarning — NCalc

```text
if([DataCorePlugin.GameRawData.Telemetry.EngineWarnings] % 2 == 1,1,0)
```

### TimeGapPlaceAhead — JavaScript

```javascript
var v = $prop("benofficial2.Relative.Ahead00.GapToPlayer");
var g = Math.abs(Number(v));
var id = String($prop("benofficial2.Relative.Ahead00.Number") || "") + "|" + String($prop("benofficial2.Relative.Ahead00.Name") || "");
var now = Date.now();

if (!$prop("benofficial2.Relative.Ahead00.RowVisible") || v == null || !isFinite(g) || g <= 0 || id === "|") {
    root.s = null;
    return 0;
}

var s = root.s;

if (!s || s.id !== id || now < s.t || now - s.t > 5000) {
    root.s = {id:id, g:g, t:now, d:0};
    return 0;
}

if (now - s.t >= 1200) {
    var diff = g - s.g;
    s.d = diff < -0.08 ? 1 : diff > 0.08 ? 2 : 0;
    s.g = g;
    s.t = now;
}

return s.d;
```

### TimeGapPlaceBehind — JavaScript

```javascript
var v = $prop("benofficial2.Relative.Behind00.GapToPlayer");
var g = Math.abs(Number(v));
var id = String($prop("benofficial2.Relative.Behind00.Number") || "") + "|" + String($prop("benofficial2.Relative.Behind00.Name") || "");
var now = Date.now();

if (!$prop("benofficial2.Relative.Behind00.RowVisible") || v == null || !isFinite(g) || g <= 0 || id === "|") {
    root.s = null;
    return 0;
}

var s = root.s;

if (!s || s.id !== id || now < s.t || now - s.t > 5000) {
    root.s = {id:id, g:g, t:now, d:0};
    return 0;
}

if (now - s.t >= 1200) {
    var diff = g - s.g;
    s.d = diff < -0.08 ? 1 : diff > 0.08 ? 2 : 0;
    s.g = g;
    s.t = now;
}

return s.d;
```

### OvertakeActivationDistance — JavaScript

```javascript
var p = function(n) { return $prop(n); };
var car = String(p("DataCorePlugin.GameData.CarModel") || "");
var session = String(p("DataCorePlugin.GameRawData.Telemetry.SessionNum"));
var key = car + "|" + session;
var t = Date.now();

if (!car) {
    root.s = null;
    return 0;
}

var tc = !!p("benofficial2.Car.HasTC");
var ab = !!p("benofficial2.Car.HasABS");
var er = !!p("benofficial2.Car.HasErs");

var vals = [
    p("DataCorePlugin.GameData.TCLevel"),
    p("DataCorePlugin.GameData.ABSLevel"),
    p("DataCorePlugin.GameData.BrakeBias")
];

var valid = [tc, ab, true];
var s = root.s;

if (!s || s.key !== key || t < s.t || t - s.t > 5000) {
    s = root.s = {
        key:key, t:t,
        v:[null,null,null],
        until:[0,0,0]
    };
}

var m = 128 + (tc ? 1 : 0) + (ab ? 2 : 0) + (er ? 4 : 0);

for (var i = 0; i < 3; i++) {
    var n = Number(vals[i]);

    if (!valid[i] || vals[i] == null || !isFinite(n)) {
        s.v[i] = null;
        s.until[i] = 0;
        continue;
    }

    if (s.v[i] !== null && Math.abs(n - s.v[i]) > 0.005)
        s.until[i] = t + 2500;

    s.v[i] = n;

    if (t < s.until[i])
        m += 16 * Math.pow(2,i);
}

s.t = t;
return m;
```

### FrontARB — NCalc

```text
if([benofficial2.Car.HasPushToPassTimer] and [benofficial2.PushToPass.TimeLeft] > 0 and [benofficial2.PushToPass.TimeLeft] < 999,[benofficial2.PushToPass.TimeLeft],0)
```

### RearARB — NCalc

```text
if([benofficial2.Car.HasPushToPassCooldown] and [benofficial2.PushToPass.Cooldown] > 0 and [benofficial2.PushToPass.Cooldown] < 999,[benofficial2.PushToPass.Cooldown],0)
```

### DrsState — NCalc

```text
if([DataCorePlugin.GameData.DRSOpenPercent] > 0,1,if([DataCorePlugin.GameData.DRSEnabled],1,0))
```

### SpeedKmh — Property / Propiedad

```text
DataCorePlugin.GameData.SpeedKmh
```

### Gear — Property / Propiedad

```text
DataCorePlugin.GameData.Gear
```
