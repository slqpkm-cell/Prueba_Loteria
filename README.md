# Sugeridor Melate & Melate Retro

Aplicación web de una sola página que analiza el histórico de sorteos y propone combinaciones
para **Melate (6/56)**, **Melate Retro (6/39)**, **Revancha** y **Revanchita**.

Todo se ejecuta en el navegador: no hay servidor, ni dependencias, ni build. Los datos que cargues
no salen de tu equipo.

## Uso

Abre `index.html` en cualquier navegador moderno (doble clic basta).

## Aviso

Cada sorteo es independiente y **todas las combinaciones tienen exactamente la misma probabilidad**.
Ningún análisis de resultados pasados aumenta esa probabilidad. Esta herramienta aplica criterios
estadísticos como apoyo para *elegir* números, con fines informativos y de entretenimiento.
La pestaña **Backtest** permite comprobar el rendimiento real frente al azar puro — el resultado
esperado es que no lo supere. Juega con responsabilidad.

## Cargar el historial

La app no incluye resultados: hay que cargarlos. Fuente de referencia, **Lotería Nacional**:

- Melate Retro — <https://www.loterianacional.gob.mx/MelateRetro/Resultados>
- Melate — <https://www.loterianacional.gob.mx/Melate/Resultados>
- Histórico completo en CSV — `https://www.loterianacional.gob.mx/Documentos/Historicos/Melate.csv`
  y `Melate-Retro.csv` (mismos archivos servidos también por `pronosticos.gob.mx`, usado como respaldo)

Cuatro maneras de cargarlo, en la pestaña **Datos**:

| Opción | Cuándo usarla |
|---|---|
| **A · Subir archivo** | La más fiable. Descarga el CSV oficial y súbelo. |
| **B · Descarga directa** | Intenta bajar el CSV desde los dominios oficiales. Suele fallar por CORS; es normal. |
| **C · Datos simulados** | Sorteos aleatorios ficticios para probar la interfaz sin datos reales. Aparecen siempre marcados como simulados. |
| **D · Pegar texto** | Acepta el CSV oficial, el texto copiado de la página de resultados (varias líneas por concurso) o un sorteo por línea. |

El parser tolera comas, punto y coma, tabuladores, espacios y guiones, e ignora automáticamente
fechas, números de concurso e importes de la bolsa. El historial cargado se guarda en
`localStorage` para no repetir el proceso en cada visita.

## Qué hace

**Análisis** — frecuencia por número con desviación sobre lo esperado, atraso e índice de atraso,
distribución de la suma, reparto par/impar y bajo/alto, decenas, terminaciones, parejas más
frecuentes y repeticiones respecto al sorteo anterior.

**Sugerencias** — cada número recibe una puntuación que combina frecuencia histórica, frecuencia
reciente, atraso y "frialdad", con pesos ajustables y seis preajustes. Esa puntuación pondera un
muestreo aleatorio sin reemplazo, con un ajuste de afinidad según las parejas ya elegidas. Las
combinaciones deben superar filtros estructurales (rango de suma, equilibrio par/impar, consecutivos,
dispersión por decenas, combinación no repetida en el historial) y se pueden fijar o excluir números
a mano. Resultado exportable a CSV o al portapapeles.

**Backtest** — reserva los últimos *N* sorteos, recalcula el análisis usando sólo la información
anterior a cada uno, genera combinaciones y compara los aciertos contra combinaciones puramente
aleatorias y contra el valor teórico.

**Verificar** — cuenta aciertos de tus combinaciones frente a un resultado.

## Notas técnicas

- Un único archivo `index.html` sin dependencias externas; funciona sobre `file://`.
- Tema claro y oscuro según las preferencias del sistema; diseño adaptable a móvil.
- El "índice de plausibilidad estructural" (0–100) mide cuánto se parece una combinación a un sorteo
  típico. **No es una probabilidad de ganar ni la modifica.**

Este proyecto no está afiliado ni respaldado por Lotería Nacional, Pronósticos para la Asistencia
Pública ni ninguna entidad oficial.
