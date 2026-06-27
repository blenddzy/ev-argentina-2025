# 🔋 EV Argentina 2025: ¿Boom real o ilusión estadística?

Análisis exploratorio de la adopción de vehículos eléctricos en Argentina (2021–2026)  
desde una perspectiva de negocio y análisis de mercado.

---

## 🎯 Pregunta central

Argentina cerró 2025 con **+130% de crecimiento** en autos 100% eléctricos.  
Pero son **1.279 unidades** sobre **611.000 patentamientos totales** — 2 de cada 1.000 autos.

**¿Es tendencia estructural o efecto de un decreto puntual?**

---

## 📊 Análisis incluidos

| # | Análisis | Insight clave |
|---|----------|---------------|
| 1 | Evolución histórica 2021–2025 por tecnología | El 86% del mercado electrificado sigue siendo HEV tradicional |
| 2 | Serie mensual BEV con hitos regulatorios | Los picos de ventas coinciden con vencimientos de cupo, no con demanda genuina |
| 3 | Reconfiguración del mercado por marca | BYD pasó del 5% al 33% en un año. Coradir cayó del 24% al 6% |
| 4 | Accesibilidad real (salarios vs precio) | El BEV más barato cuesta ~14 salarios mínimos post-decreto |
| 5 | Brecha de infraestructura | 260 cargadores públicos para un parque que crece 760% interanual |
| 6 | Proyección 2026–2028 con escenarios | Base: ~7.000 BEV en 2026. Masa crítica (10% mercado) recién en 2030+ |
| 7 | Mapa precio vs volumen (mercado completo) | El 88% del volumen está en USD 10k–30k. Los BEV casi no existen ahí |
| 8 | Mix tecnológico por banda de precio | Los HEV dominan la banda USD 30-45k. Por debajo, nafta es prácticamente exclusiva |
| 9 | Premio de precio por tecnología | HEV: +25-38% vs nafta. BEV: +52-72%. Amortización en 6-10 años |
| 10 | Mercado completo en salarios mínimos | No hay un solo segmento donde el BEV sea más accesible que el nafta equivalente |

---

## 🗂️ Estructura del proyecto

```
ev-argentina-2025/
├── data/
│   └── raw/
│       ├── patentamientos_anuales.csv     # BEV + HEV + PHEV + MHEV 2021-2025
│       ├── bev_mensual.csv                # Patentamientos BEV mes a mes 2024-2026
│       ├── market_share_marcas.csv        # Cuota por marca 2024 vs 2025
│       ├── modelos_bev.csv                # Top modelos, precios y autonomías
│       ├── accesibilidad_salarial.csv     # Salario mínimo vs precio BEV histórico
│       └── infraestructura_carga.csv      # Cargadores públicos por zona
├── notebooks/
│   └── ev_argentina_analisis.ipynb        # Análisis completo
└── outputs/
    ├── 01_evolucion_historica.png
    ├── 02_serie_mensual_bev.png
    ├── 03_market_share_marcas.png
    ├── 04_accesibilidad.png
    ├── 05_infraestructura.png
    └── 06_proyeccion.png
```

---

## 🔧 Stack técnico

- **Python 3.11** — pandas, matplotlib
- **Jupyter Notebook** — análisis interactivo
- **Fuentes:** ACARA-SIOMAA, Chequeado, Autoblog.ar, Infobae, pv-magazine LatAm, INDEC

---

## ⚠️ Nota sobre los datos

Los datos mensuales de ACARA-SIOMAA **no son de acceso libre**. Los meses marcados como
*estimado* en el dataset se construyeron a partir de fuentes periodísticas verificadas
con un margen de error de ±10%. Los datos confirmados corresponden a reportes oficiales
publicados por ACARA desde septiembre 2025, cuando comenzó el reporte mensual de BEV.

---

## 📌 Conclusiones principales

1. **El crecimiento es real pero inflado por política regulatoria.** El Decreto 49/2025 generó
   un efecto de acumulación de stock. La demanda mensual genuina es ~150–300 unidades sin efectos de cupo.

2. **El mercado BEV es hoy segmento ABC1.** Compradores urbanos con garaje, flotas corporativas
   y early adopters. La masificación real requiere BEV por debajo de USD 15.000.

3. **BYD es el gran ganador.** En 2026, el BYD Dolphin Mini representa el 61% de las ventas BEV mensuales.
   La industria automotriz argentina ya tiene un nuevo líder de segmento.

4. **La infraestructura es el próximo cuello de botella.** Con proyección de 15.000+ BEV activos para 2027
   y solo 1.000 cargadores públicos planeados, el ratio se vuelve crítico en zonas urbanas.

---

*Autor: Federico Gregori | [github.com/blenddzy](https://github.com/blenddzy) | Junio 2026*
