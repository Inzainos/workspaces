# 🗓️ Reporte mensual — Sentinel Omega
*Generado 2026-11-29 18:34 hora MX — ventana 31 días*

## Resumen
- Ciclos corridos: **104**
- Fantasma medio del periodo: **10.3**
- Fantasma máximo: **21.4**
- Breaches del Muro: **14**
- Asertividad viva del periodo: **6%** (n=592 resueltas)

## Cimática
- Patrones `general`: 727 (frecuencia máx 10)
- Patrones `nodo`: 2121 (frecuencia máx 15)

| Patrón | Ámbito | Evento asociado | Frecuencia |
|---|---|---|---:|
| 1562 | nodo 35 | SISMO_M5 | 15 |
| 163 | nodo 14 | SISMO_M6 | 12 |
| 313 | nodo 14 | SISMO_M6 | 11 |
| 800 | general | SISMO_M5 | 10 |
| 1568 | nodo 35 | SISMO_M5 | 10 |
| 801 | nodo 48 | SISMO_M5 | 9 |
| 1652 | nodo 14 | SISMO_M5 | 9 |
| 451 | general | SISMO_M6 | 8 |
| 452 | nodo 35 | SISMO_M6 | 8 |
| 456 | nodo 14 | SISMO_M6 | 8 |

## ✅ Aciertos — Últimos 31 días

| Métrica | Valor |
|---------|-------|
| **Aciertos** | 2595 |
| **Fallos** | 10597 |
| **Falsos positivos** | 0 |
| **Tasa de acierto** | 19.7% `▓▓░░░░░░░░░░` |
| **Total predicciones** | 13192 |

![Distribución de veredictos](graficas/aciertos_31d_pastel.png)

### 🤖 Desempeño por Bot

| Bot | Aciertos | Tasa | Confianza | Ventana declarada |
|-----|----------|------|-----------|--------------------|
| omega | 766/2174 | 35% `▓▓▓░░░░░` | 0.37 | 7.8h |
| beta1 | 618/2174 | 28% `▓▓░░░░░░` | 0.29 | 7.8h |
| padre | 462/2174 | 21% `▓▓░░░░░░` | 0.22 | 7.8h |
| alfa1 | 429/2174 | 20% `▓▓░░░░░░` | 0.21 | 7.8h |
| delta | 248/2174 | 11% `▓░░░░░░░` | 0.12 | 7.8h |
| beta2 | 63/2174 | 3% `░░░░░░░░` | 0.03 | 7.8h |
| jupiter | 8/74 | 11% `▓░░░░░░░` | 0.21 | 229.2h |
| alfa2 | 1/74 | 1% `░░░░░░░░` | 0.30 | 229.2h |

![Desempeño por bot](graficas/aciertos_31d_barras.png)

![Fantasma medio diario](graficas/mensual_fantasma.png)
![Alertas por día](graficas/mensual_alertas.png)
![Breaches del Muro por día](graficas/mensual_breaches.png)