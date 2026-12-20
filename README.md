# RappiPlus: rentabilidad, embudo de conversión y retención

Análisis integral del servicio RappiPlus para apoyar decisiones de negocio con datos. El proyecto responde cinco preguntas: ¿son confiables los datos?, ¿el negocio es rentable?, ¿dónde se pierden los usuarios?, ¿los usuarios regresan? y ¿un cambio en el checkout mejora la conversión?

**Herramientas:** Python (Pandas, Matplotlib, Seaborn, SciPy/Statsmodels), SQL (PostgreSQL), Power BI.

---

## Hallazgos principales

| Pregunta | Resultado |
|---|---|
| ¿Es rentable? | Sí. Enero a junio de 2025: ingresos de 9,6 M, profit de 2,91 M y **30,3 % de margen de profit**. El marketing equivale al 29,9 % del revenue. |
| ¿Qué producto es un problema? | **Laptop-Gaming-16GB** es el único producto que pierde dinero. El **17,6 % de los pedidos** se vende por debajo del costo. |
| ¿Dónde se pierden los usuarios? | La conversión final del embudo es del **49,47 %** (7.796 → 3.857 usuarios). El **tramo de pago** concentra el **64 %** de los usuarios perdidos. |
| ¿Los usuarios regresan? | La retención es estable, de **~42 %** en las semanas 1 a 3, sin diferencias claras entre cohortes (8.000 usuarios, enero a mayo de 2025). |
| ¿El nuevo checkout mejora la conversión? | **No hay evidencia.** El tratamiento muestra 0,6 puntos porcentuales más, pero el test z da **p = 0,416**, compatible con el azar. |

**Recomendación:** revisar la experiencia de checkout y pago antes de invertir en adquisición, y revisar el precio o el costo de Laptop-Gaming.

---

## Qué hice

1. **Calidad de datos:** limpieza y validación de 25.100 pedidos más los catálogos y el gasto de marketing. Revisé nulos, duplicados, fechas, montos y devoluciones, y traté los valores atípicos (10 pedidos concentraban el 81,4 % del revenue en las filas marcadas).
2. **Rentabilidad:** cálculo de ingresos, costos, marketing y profit, y de ticket promedio, cantidad promedio por orden y producto más vendido.
3. **Embudo de conversión (SQL):** usuarios únicos por etapa y tasa de conversión entre etapas, con consultas SQL sobre la tabla de eventos.
4. **Retención por cohortes (SQL):** cohorte por mes de registro y retención semanal.
5. **Test A/B:** test z de proporciones sobre el nuevo diseño del checkout (alfa = 0,05).
6. **Dashboard en Power BI:** dos páginas, un resumen ejecutivo y un detalle.

---

## Dashboard

Página 1, resumen ejecutivo: KPIs, ingresos y profit por mes, acumulados YTD y margen bruto por producto.

![Resumen ejecutivo](dashboard/pagina_1_resumen.png)

Página 2, detalle por pedido: filtros por mes, categoría y país, con formato condicional sobre el margen bruto.

![Detalle](dashboard/pagina_2_detalle.png)

📁 **Archivos del dashboard (.pbix y CSV limpios):** [Carpeta de Google Drive](https://drive.google.com/drive/folders/1bTRknx_mSX9SCwxVoZJzOQwljTPkxerc)

---

## Limitaciones

- El orden de las etapas del embudo es una suposición, porque `timestamp_evento` solo trae la fecha.
- "Retenido" significa `activo = 1` en ese punto del tiempo, no actividad acumulada.
- Solo se observan 3 semanas por usuario.

---

## Estructura del repositorio

```
rappiplus-analisis-integral/
├── README.md
├── RappiPlus_analisis_integral.ipynb
└── dashboard/
    ├── pagina_1_resumen.png
    └── pagina_2_detalle.png
```

## Cómo reproducirlo

Los datos provienen del programa Data Analyst de TripleTen y no se incluyen en este repositorio. Las credenciales de la base de datos se omitieron en el notebook (`TU_USUARIO`, `TU_CONTRASEÑA`, etc.).

---

**Autor:** Ángel José Oyola Linares · [LinkedIn](https://www.linkedin.com/in/angel-oyola) · angeljol2011@gmail.com
