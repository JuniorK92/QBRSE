# Configuración Completa de Terrenos Oficiales y Creator DLCs (Arma 3)

> **Nota técnica para el agente:** Los mapas marcados con detección dinámica (`nearestLocations`) tienen cientos de localidades o geometría irregular; en esos casos, usa el centro y radio indicados para el círculo inicial y deja que `nearestLocations [[worldSize/2, worldSize/2, 0], ["NameCityCapital", "NameCity", "NameVillage", "NameLocal"], worldSize]` pueble automáticamente los puntos de `city_spawn`.

---

## A. Juego Base y Expansiones Oficiales (Bohemia Interactive)

### 1. Altis (Base)
- **worldName:** `Altis`
- **Tamaño (`worldSize`):** `30720` m (30.72 km × 30.72 km)
- **Centro jugable recomendado:** `[15360, 15360, 0]`
- **Radio inicial recomendado:** `12000` m
- **Zonas a excluir (`ban`):** Conservar los marcadores originales del escenario base y aplicar chequeo estricto de `surfaceIsWater`.

### 2. Stratis (Base)
- **worldName:** `Stratis`
- **Tamaño (`worldSize`):** `8192` m (8.19 km × 8.19 km)
- **Centro jugable recomendado:** `[4096, 4096, 0]`
- **Radio inicial recomendado:** `3200` m
- **Regiones principales (`city_spawn`):** Agia Marina `[2980, 6000, 0]`, Camp Rogain `[5010, 5880, 0]`, Air Station Mike-26 `[4330, 3810, 0]`, Kamino Firing Range `[6440, 5350, 0]`, Girna `[2040, 2720, 0]`, Camp Tempest `[1960, 3530, 0]`, Camp Maxwell `[3280, 2930, 0]`.
- **Zonas a excluir (`ban`):** Bordes exteriores de agua (radio > `3600` m desde `[3800, 4200, 0]`).

### 3. Malden 2035 (DLC Malden)
- **worldName:** `Malden`
- **Tamaño (`worldSize`):** `12288` m (12.28 km × 12.28 km)
- **Centro jugable recomendado:** `[5500, 6200, 0]` (La isla principal está desplazada hacia el oeste; el este es océano abierto).
- **Radio inicial recomendado:** `4800` m
- **Regiones principales (`city_spawn`):** La Trinité `[7100, 7000, 0]`, Airport `[8050, 10150, 0]`, Le Port `[8080, 3230, 0]`, Chapoi `[5430, 4340, 0]`, Houdan `[3530, 2670, 0]`, La Pessagne `[4680, 7800, 0]`, Larche `[5610, 8680, 0]`, Sainte Marie `[6020, 5650, 0]`, Arudy `[5370, 6950, 0]`.
- **Zonas a excluir (`ban`):** Isla pequeña del noreste (Moray) y todo el océano este (`X > 9000`).

### 4. Tanoa (Expansión Apex)
- **worldName:** `Tanoa`
- **Tamaño (`worldSize`):** `15360` m (15.36 km × 15.36 km)
- **Centro jugable recomendado:** `[7680, 7680, 0]`
- **Radio inicial recomendado:** `6500` m
- **Regiones principales (`city_spawn`):** Georgetown `[5740, 10250, 0]`, Blue Pearl Industrial Port `[13500, 12100, 0]`, Lijnhaven `[11600, 2660, 0]`, Tuvanaka `[1800, 11900, 0]`, Katkoula `[5400, 4050, 0]`, Moddergat `[9400, 4100, 0]`, Saint-George Airstrip `[11700, 3150, 0]`, Aeropuerto de Tanoa `[7050, 7250, 0]`, Regina `[5050, 8700, 0]`.
- **Zonas a excluir (`ban`):** Canales profundos entre islas (archipiélago; exigir `!(surfaceIsWater _pos)` en cada cierre de círculo para evitar que el último punto caiga en el mar).

### 5. Livonia (Expansión Contact)
- **worldName:** `Enoch`
- **Tamaño (`worldSize`):** `12800` m (12.8 km × 12.8 km)
- **Centro jugable recomendado:** `[6400, 6400, 0]` (100% tierra firme, sin mar).
- **Radio inicial recomendado:** `5800` m
- **Regiones principales (`city_spawn`):** Topolin `[1500, 7400, 0]`, Nadbor `[6000, 4200, 0]`, Tarnow `[9300, 10900, 0]`, Gieraltow `[11400, 4400, 0]`, Lukow `[3600, 11600, 0]`, Bielawa `[1500, 9600, 0]`, Polana `[3300, 2000, 0]`, Sitnik `[11300, 9500, 0]`, Borek `[9700, 8600, 0]`, Grabin `[10700, 11200, 0]`.
- **Zonas a excluir (`ban`):** Perímetro exterior a menos de `400` m del borde (`X < 400 || X > 12400 || Y < 400 || Y > 12400`).

---

## B. Creator DLCs (Terrenos Adicionales)

### 6. Cam Lao Nam (CDLC S.O.G. Prairie Fire)
- **worldName:** `Cam_Lao_Nam`
- **Tamaño (`worldSize`):** `20480` m (20.48 km × 20.48 km)
- **Centro jugable recomendado:** `[10240, 10240, 0]`
- **Radio inicial recomendado:** `8800` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (Saigón, Da Nang, Hue, Khe Sanh, Pleiku, Phu Quoc, Base Aérea Bien Hoa, Hanoi).
- **Zonas a excluir (`ban`):** Mar de la China Meridional al este/sureste (`surfaceIsWater`), ríos anchos (Mekong/Perfume) para puntos de cierre final y perímetro exterior (`< 500` m del borde).

### 7. Khe Sanh (CDLC S.O.G. Prairie Fire)
- **worldName:** `vn_khe_sanh`
- **Tamaño (`worldSize`):** `15360` m (15.36 km × 15.36 km)
- **Centro jugable recomendado:** `[7680, 7680, 0]` (100% tierra firme, terreno montañoso y selva).
- **Radio inicial recomendado:** `6800` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (Khe Sanh Combat Base, Lang Vei, Hill 881, Hill 861, Co Roc).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 400` m del borde del mapa).

### 8. The Bra (CDLC S.O.G. Prairie Fire)
- **worldName:** `vn_the_bra`
- **Tamaño (`worldSize`):** `5120` m (5.12 km × 5.12 km — mapa compacto de acción rápida).
- **Centro jugable recomendado:** `[2560, 2560, 0]`
- **Radio inicial recomendado:** `2200` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (bases de fuego, complejos de túneles y aldeas ribereñas).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 250` m del borde) y cauces de río (`surfaceIsWater`).

### 9. Weferlingen Verano (CDLC Global Mobilization)
- **worldName:** `gm_weferlingen_summer`
- **Tamaño (`worldSize`):** `20480` m (20.48 km × 20.48 km)
- **Centro jugable recomendado:** `[10240, 10240, 0]` (100% tierra firme, frontera interalemana con bosques y pueblos densos).
- **Radio inicial recomendado:** `9200` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (Weferlingen, Helmstedt, Grasleben, Bahrdorf, Döhren, Walbeck, Mariental).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 500` m del borde).

### 10. Weferlingen Invierno (CDLC Global Mobilization)
- **worldName:** `gm_weferlingen_winter`
- **Tamaño (`worldSize`):** `20480` m (20.48 km × 20.48 km)
- **Centro jugable recomendado:** `[10240, 10240, 0]`
- **Radio inicial recomendado:** `9200` m
- **Regiones principales (`city_spawn`):** Misma distribución que `gm_weferlingen_summer` (detección automática vía `nearestLocations`).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 500` m del borde).

### 11. Gabreta (CDLC CSLA Iron Curtain)
- **worldName:** `csla_gabreta`
- **Tamaño (`worldSize`):** `16384` m (16.38 km × 16.38 km)
- **Centro jugable recomendado:** `[8192, 8192, 0]` (100% tierra firme, bosques de Bohemia / Šumava).
- **Radio inicial recomendado:** `7200` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (Železná Ruda, Sušice, Kašperské Hory, Srní, Kvilda, Modrava).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 400` m del borde).

### 12. Normandía (CDLC Spearhead 1944)
- **worldName:** `SPE_Normandy`
- **Tamaño (`worldSize`):** `15360` m (15.36 km × 15.36 km)
- **Centro jugable recomendado:** `[7680, 7680, 0]` (100% tierra firme, terreno de *bocage* y pueblos fortificados).
- **Radio inicial recomendado:** `6800` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (Saint-Lô, Carentan, Périers, Lessay, Coutances, Marigny).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 400` m del borde).

### 13. Mortain (CDLC Spearhead 1944 - Actualización)
- **worldName:** `SPE_Mortain`
- **Tamaño (`worldSize`):** `12288` m (12.28 km × 12.28 km)
- **Centro jugable recomendado:** `[6144, 6144, 0]` (100% tierra firme, colinas y valles).
- **Radio inicial recomendado:** `5400` m
- **Regiones principales (`city_spawn`):** Detección automática vía `nearestLocations` (Mortain, Hill 314, Juvigny-le-Tertre, Saint-Barthélemy, Le Neufbourg).
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 350` m del borde).

### 14. Sefrou-Ramal (CDLC Western Sahara)
- **worldName:** `SefrouRamal`
- **Tamaño (`worldSize`):** `10240` m (10.24 km × 10.24 km)
- **Centro jugable recomendado:** `[5120, 5120, 0]` (100% desierto interior).
- **Radio inicial recomendado:** `4600` m
- **Regiones principales (`city_spawn`):** Sefrou `[4300, 4800, 0]`, Ramal `[6100, 5400, 0]`, Base Aérea `[2800, 7200, 0]`, Oasis Norte `[5200, 8100, 0]`, Campamento Sur `[4900, 2100, 0]`.
- **Zonas a excluir (`ban`):** Perímetro exterior (`< 300` m del borde).

### 15. Al-Dhafra / Rub' al Khali (CDLC Reaction Forces)
- **worldName:** `rf_al_dhafra` *(Nota: Verificar en el Launcher si aparece como `rf_al_dhafra` o en el Eden Editor; Reaction Forces reutiliza assets de Western Sahara y añade variantes de entrenamiento)*
- **Tamaño (`worldSize`):** `10240` m (si aplica)
- **Centro jugable recomendado:** `[worldSize / 2, worldSize / 2, 0]`
- **Radio inicial recomendado:** `worldSize * 0.45`

---

## C. Reglas Globales de Validación para Todos los Mapas

1. **Títulos en `mission.sqm` (`briefingName`) y `description.ext` (`onLoadName`):**
   - Usar el formato: `"YoRah's Battle Royale - <Nombre Legible del Mapa>"` (ej. `"YoRah's Battle Royale - Cam Lao Nam"`, `"YoRah's Battle Royale - Normandy"`).
2. **Carga de CDLCs al jugar:**
   - Para que Arma 3 muestre y ejecute los escenarios de un Creator DLC (ej. `Cam_Lao_Nam`, `gm_weferlingen_summer`, `SPE_Normandy`, `csla_gabreta`, `SefrouRamal`), **el Creator DLC correspondiente debe estar marcado/cargado en el Arma 3 Launcher** antes de iniciar el juego.
3. **Ajuste de tiempos de zona según tamaño (`worldSize`):**
   - Mapas pequeños (`<= 8192` m: `Stratis`, `vn_the_bra`): reducir el tiempo entre cierres de zona en un `25%` para mantener el ritmo arcade.
   - Mapas medianos (`10240` m a `16384` m: `Malden`, `Enoch`, `Tanoa`, `SefrouRamal`, `SPE_Normandy`, `csla_gabreta`, `vn_khe_sanh`): tiempos estándar escalados.
   - Mapas grandes (`>= 20480` m: `Altis`, `Cam_Lao_Nam`, `gm_weferlingen_summer`): tiempos completos originales.