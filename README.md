# Variabilidad cerebral: atención a lo largo de la sesión y de la frase

Código del proyecto final de **IIC3800 — Modelos de aprendizaje en neurociencia cognitiva e IA**
(Pontificia Universidad Católica de Chile, 2026).

Alonso Casanova · Víctor Bórquez

Analizamos la potencia alfa (8–12 Hz) del EEG de 19 oyentes italianos que escucharon 216 frases
en seis condiciones, en dos escalas de tiempo: la de los minutos (hipótesis A) y la de los
segundos (hipótesis B), más una predicción espacial común a las dos.

## Los notebooks

Cada uno es autocontenido y trae sus salidas guardadas, así que se pueden leer sin ejecutarlos.

| Notebook | Qué hace | Resultado principal |
|---|---|---|
| `01_hipotesis_espacial_simple.ipynb` | Predicción espacial: ¿pesa más el estado previo atrás o adelante? | b(post) − b(front) = −0,034; IC 95 % [−0,068; 0,001]; 9/19 |
| `02_hipotesis_B_simple.ipynb` | Hipótesis B: ¿depende el peso del estado previo de que la frase se entienda? | Δ = −0,018; p = 0,734; 6/18 · temporal Δ⁽²⁾−Δ⁽¹⁾ = −0,043; p = 0,769 |
| `03_ia_svm.ipynb` | SVM de la hipótesis B: clasificar frases comprensibles vs. incomprensibles | 0,511; IC 95 % [0,494; 0,528]; p = 0,101 |
| `04_hipotesis_A_simple.ipynb` | Hipótesis A (análisis clásico + SVM + controles + sensibilidad) | +3,16 dB entre Q₁ y Q₄; d = 1,16; 17/19 · SVM 0,635 |

Las tablas del informe salen de estos cuatro archivos y de ningún otro.



## Decisiones comunes a los cuatro

- **Banda alfa**: 8–12 Hz, ondículas de Morlet con f/2 ciclos, ensayo por ensayo, en decibeles.
- **Electrodos**: nueve posteriores alrededor de POz, O1, Oz y O2, y nueve frontales alrededor
  de Fz. El mismo número en cada grupo, para que una región no parezca menos ruidosa sólo por
  promediar más canales.
- **Ventana del silencio previo**: −1,2 a −0,6 s. Se cierra antes de la cruz de fijación
  (−0,51 s), que por sí sola ya baja la alfa.
- **Pruebas**: t de una muestra o pareada, de un lado, con el participante como unidad
  independiente. Se reporta el IC 95 % y la d de Cohen.

## Reproducibilidad

Las pruebas t son deterministas. Los SVM usan un submuestreo aleatorio para balancear las
clases, así que entre corridas los valores pueden moverse en el último dígito (por ejemplo,
t = 5,26 o 5,27 en el SVM de la hipótesis A). Las conclusiones no cambian.
