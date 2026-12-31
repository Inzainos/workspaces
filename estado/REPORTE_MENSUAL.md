# 🗓️ Reporte mensual — Sentinel Omega
*Generado 2026-12-31 17:47 hora MX — ventana 31 días*

## Resumen
- Ciclos corridos: **86**
- Fantasma medio del periodo: **9.7**
- Fantasma máximo: **14.4**
- Breaches del Muro: **27**
- Asertividad viva del periodo: **12%** (n=424 resueltas)

## Cimática
- Patrones `general`: 803 (frecuencia máx 10)
- Patrones `nodo`: 2331 (frecuencia máx 15)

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
| **Aciertos** | 1892 |
| **Fallos** | 7532 |
| **Falsos positivos** | 0 |
| **Tasa de acierto** | 20.1% `▓▓░░░░░░░░░░` |
| **Total predicciones** | 9424 |

![Distribución de veredictos](graficas/aciertos_31d_pastel.png)

### 🤖 Desempeño por Bot

| Bot | Aciertos | Tasa | Confianza | Ventana declarada |
|-----|----------|------|-----------|--------------------|
| omega | 536/1553 | 35% `▓▓▓░░░░░` | 0.36 | 8.0h |
| beta1 | 450/1553 | 29% `▓▓░░░░░░` | 0.30 | 8.0h |
| padre | 338/1553 | 22% `▓▓░░░░░░` | 0.22 | 8.0h |
| alfa1 | 290/1553 | 19% `▓░░░░░░░` | 0.20 | 8.0h |
| delta | 214/1553 | 14% `▓░░░░░░░` | 0.12 | 8.0h |
| beta2 | 64/1553 | 4% `░░░░░░░░` | 0.04 | 8.0h |
| alfa2 | 0/53 | 0% `░░░░░░░░` | 0.30 | 234.3h |
| jupiter | 0/53 | 0% `░░░░░░░░` | 0.20 | 234.3h |

![Desempeño por bot](graficas/aciertos_31d_barras.png)

![Fantasma medio diario](graficas/mensual_fantasma.png)
![Alertas por día](graficas/mensual_alertas.png)
![Breaches del Muro por día](graficas/mensual_breaches.png)