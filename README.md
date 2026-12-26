# Expedición Riemann

Cálculo certificado de coeficientes de Li/Keiper-Li λₙ por triple camino.

**Autor:** Camilo Olivárez Sepúlveda
**Fecha:** diciembre de 2026

## Resultados certificados

| n | λₙ | Acuerdo entre caminos |
| --- | --- | --- |
| 100 | 118.603775376791329927364698397937926933 | ~3×10⁻⁴⁴ |
| 1000 | 2326.0531616864664574 | 10⁻³³ a 10⁻³⁹ |
| 10000 | 34736.5797322416137401806094781456 | 2.0×10⁻²⁹ y 1.5×10⁻²⁴ |
| 20000 | 76437.98262969265340169524160 | 4.3×10⁻²⁹ y 3.3×10⁻²⁴ |

λ₁₀₀₀₀ coincide con el valor publicado por Johansson (34736.579732242)
hasta donde él publica. λ₂₀₀₀₀ va más allá de su cálculo publicado,
con el mismo método que certificó los anteriores.

## Método

Función generadora:

    Σ_{n≥1} (λₙ/n) zⁿ = log ξ(1/(1−z)) − log ξ(1)

con ξ(s) = ½ s(s−1) π^(−s/2) Γ(s/2) ζ(s) y ξ(1) = ½.

Extracción por muestreo en el círculo z = r·e^(iθ):

    λₙ = n·r^(−n) · (1/M) Σₖ [log ξ(1/(1−r·e^(iθₖ))) − log(1/2)]·e^(−inθₖ)

Cada λₙ se calcula por tres caminos independientes:

1. **log ξ con predictor**, radio r₁.
2. **Derivada ξ′/ξ**, mismo radio, sin logaritmo ni fases:
   λₙ = r^(−(n−1)) · coeficiente (n−1)-ésimo de (ξ′/ξ)(s)/(1−z)²,
   con ξ′/ξ(s) = 1/s + 1/(s−1) − (log π)/2 + digamma(s/2)/2 + ζ′(s)/ζ(s).
3. **log ξ con predictor**, radio r₂ > r₁.

## El predictor trapezoidal

El cosido de fase de log ξ a ciegas pierde vueltas cerca de θ = 0,
donde la fase corre más de media vuelta entre puntos vecinos.
En λ₁₀₀₀ eso produjo basura de millones, distinta en cada radio.

La cura: el salto de fase entre puntos vecinos se predice con la derivada,

    Δf ≈ i·z·F′(z)·Δθ,   F′(z) = (ξ′/ξ)(1/(1−z))/(1−z)²

y el cosido solo elige el número de vueltas más cercano a la predicción.
Con predictor, el camino del logaritmo cae sobre el valor de la derivada
en λ₁₀₀₀, λ₁₀₀₀₀ y λ₂₀₀₀₀.

## Arbitraje de λ₂₀₀₀₀

Dos candidatas previas discrepaban:

- Directa: 76437.98262969265
- Encierro por des-aliasing: [76442.24, 76443.06]

El triple camino dio 76437.98262969265340169524160, con diferencias
de 4.3×10⁻²⁹ (log, r = 0.9994) y 3.3×10⁻²⁴ (log, r = 0.9995) contra
la derivada. Gana la directa. El encierro queda descartado: salía alto
por la amplificación del des-aliasing (~18700×).

## Nota

La positividad de λₙ para todo n equivale a la hipótesis de Riemann
(criterio de Li). Estos valores son positivos, como todos los calculados
hasta la fecha, pero ningún cálculo finito demuestra la hipótesis.
Lo que aquí se certifica es la cifra, por triple camino, no la conjetura.

## Cómo reproducir

Parámetros exactos de cada cálculo certificado:

| n | Radio r₁ (log y derivada) | Radio r₂ (log) | Muestras M | Precisión |
| --- | --- | --- | --- | --- |
| 100 | 0.88 | 0.90 | 4096 | 50 dígitos |
| 1000 | 0.988 | 0.99 | 8192 | 50 dígitos |
| 10000 | 0.9988 | 0.9990 | 65536 | 80 dígitos |
| 20000 | 0.9994 | 0.9995 | 131072 | 80 dígitos |

El radio sigue la regla r₁ = 1 − 12/n, r₂ = 1 − 10/n.

Procedimiento, para cada camino:

1. Muestrear θₖ = 2πk/M, k = 0…M/2 (la otra mitad, por conjugación).
2. En cada punto, s = 1/(1 − r·e^(iθₖ)). Evaluar ζ(s) y ζ′(s)
   con mpmath a la precisión de la tabla (mp.dps = 50 para
   n = 100 y n = 1000, mp.dps = 80 para n = 10000 y n = 20000).
33. Camino log: f(θₖ) = log ξ(s) − log(1/2), con cosido de fase
   guiado por el predictor Δf ≈ i·z·F′(z)·Δθ.
   Sin predictor el resultado es basura: es el fallo documentado arriba.
4. Camino derivada: g(θₖ) = (ξ′/ξ)(s)/(1−z)², sin cosido.
5. Extraer el coeficiente por suma discreta:
   λₙ = n·r^(−n)·(1/M)Σₖ f(θₖ)e^(−inθₖ) en el camino log,
   λₙ = r^(−(n−1))·(1/M)Σₖ g(θₖ)e^(−i(n−1)θₖ) en el de la derivada.
6. Guardar cada camino terminado en un JSON parcial, para no perder
   horas de cálculo si el proceso se corta.

Validación: antes de fiarse de un n nuevo, reproducir λ₁₀₀ y λ₁₀₀₀
y comprobar que salen las cifras de la tabla de resultados.
En λ₁₀₀₀, además, el cosido a ciegas debe fallar (basura de millones)
y el predictor debe curarlo: si no pasa eso, el código no es este método.

Criterio de certificación: los tres caminos de acuerdo, con diferencias
contra la derivada de 10⁻²⁴ o mejores. Si un camino se sale, no hay
cifra certificada: hay diagnóstico.
