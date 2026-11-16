# LABORATORIO 12: Tratamiento de la señal EEG, ritmos cerebrales, filtro ICA y extracción de características

## INTRODUCCIÓN

El electroencefalograma registra en el cuero cabelludo la actividad eléctrica de millones de neuronas de la corteza que se activan de forma sincronizada. Es la técnica no invasiva con mejor resolución temporal y se usa para diagnosticar epilepsia, estudiar el sueño, medir la carga cognitiva y construir interfaces cerebro computadora. Su dificultad está en el tamaño: mide entre 20 y 100 µV, unas cien veces menos que el ECG, de modo que un parpadeo, un músculo de la cara o la red eléctrica pueden ser más grandes que el propio cerebro. Por eso el EEG nunca se analiza crudo, sino que pasa por una cadena de filtrado, limpieza de artefactos, extracción de características y clasificación.

En este laboratorio se recorrió esa cadena con siete registros de EEG de un mismo participante adquiridos con BITalino en una derivación frontal de un solo canal, en cinco condiciones: reposo con ojos cerrados, ojos abiertos, parpadeo y masticación provocados, música relajante y música estresante. Primero se revisaron los datos: saturación, espectro, interferencias y calidad de cada archivo. Después se filtró la señal, se midió la potencia de los ritmos delta, theta, alfa, beta y gamma, se limpiaron los artefactos con una variante de ICA para un solo canal, se cortó cada registro en épocas de 2 s descritas por 22 características y se compararon cinco clasificadores. Al final se comprobó si el modelo reconocía la condición o el equipo con el que se grabó cada registro.

## OBJETIVOS

- Describir el origen del EEG, sus ritmos, el sistema 10-20 y los artefactos que lo contaminan, y relacionarlos con los registros adquiridos.
- Leer los registros de BITalino, convertirlos a microvoltios y evaluar su calidad mediante la saturación, el espectro y la detección de interferencias.
- Filtrar el EEG, explicar el aliasing de la red eléctrica y calcular la potencia absoluta y relativa de cada banda con el método de Welch.
- Aplicar ICA para separar el cerebro de los artefactos y adaptar el método a un solo canal mediante Wavelet-ICA.
- Segmentar la señal en épocas y extraer características de potencia, cocientes, espectrales, de Hjorth y estadísticas.
- Comparar cinco clasificadores con una validación por bloques e identificar variables de confusión que inflen el resultado.

## TEORÍA

### 1. Origen y características del EEG

El EEG nace de los potenciales postsinápticos que ocurren de forma sincronizada en poblaciones de neuronas piramidales de la corteza orientadas en paralelo. Un electrodo no registra una neurona aislada, sino la suma de millones de ellas, de manera parecida a un micrófono afuera de un estadio que no escucha a un hincha pero sí el grito sincronizado de toda la tribuna.

Antes de llegar al electrodo, la señal atraviesa las meninges, el líquido cefalorraquídeo, el cráneo y la piel. El cráneo es muy resistivo, así que la señal llega con una amplitud de 20 a 100 µV, mientras que el ECG mide de 1 a 5 mV. Un parpadeo, apretar la mandíbula o un cable cercano generan de 10 a 50 veces más voltaje que el EEG.

El EEG tampoco es estacionario. El ECG en reposo repite casi idéntico su ciclo P-QRS-T, pero la frecuencia y la varianza del EEG cambian en milisegundos según la actividad mental. Por eso se analiza en ventanas cortas llamadas épocas, de 1 a 4 s, dentro de las cuales la señal es casi estacionaria.

Además, el cráneo dispersa el campo eléctrico por todo el cuero cabelludo. Este fenómeno, llamado conducción de volumen, hace que dos electrodos lejanos lean la misma fuente: si solo se activa la corteza auditiva izquierda, su actividad llega hasta C4 y una correlación entre C3 y C4 sugeriría una comunicación entre hemisferios que no existe.

### 2. Sistema 10-20 y montaje

El sistema internacional 10-20 ubica los electrodos en proporciones del 10 % y del 20 % de la distancia entre el nasion y el inion y de la distancia entre ambos oídos, de modo que en cualquier cabeza caigan sobre las mismas áreas. La letra indica el lóbulo, Fp prefrontal, F frontal, C central, T temporal, P parietal y O occipital; los números impares corresponden al hemisferio izquierdo, los pares al derecho y la letra z a la línea media.

El voltaje de un electrodo siempre se mide respecto de una referencia, y si esta se contamina, contamina todos los canales. En este laboratorio se usó un solo canal bipolar, con el electrodo positivo en Fp1, el negativo en Fp2 y la referencia en O2. Son puntos prefrontales, cercanos a los ojos y a los músculos de la frente.

<div align="center">

<img src="../../Resources/Lab12_EEG_montaje.png" width="700" alt="Montaje frontal de un canal con BITalino">

Figura 1. Montaje frontal de un canal con BITalino: Fp1 positivo, Fp2 negativo y referencia en O2.

</div>

### 3. Ritmos cerebrales

El EEG se describe por bandas de frecuencia, porque cada velocidad de oscilación refleja un estado distinto de las redes tálamo-corticales.

| Ritmo | Rango | Estado asociado |
|---|---|---|
| Delta | 0.5 a 4 Hz | Sueño profundo; en un adulto despierto puede indicar lesión o encefalopatía |
| Theta | 4 a 8 Hz | Somnolencia, meditación profunda y memoria de trabajo |
| Alfa | 8 a 13 Hz | Reposo con ojos cerrados, sobre todo en la zona occipital; desaparece al abrir los ojos o concentrarse |
| Mu | 8 a 12 Hz en C3, Cz y C4 | Corteza motora; disminuye al mover o imaginar un movimiento |
| Beta | 13 a 30 Hz | Ojos abiertos, atención activa, cálculo y control motor; su exceso frontal se asocia con estrés |
| Gamma | Más de 30 Hz | Integración multisensorial y percepción; en la superficie está muy contaminada por actividad muscular |

De 0.5 a 8 Hz predomina una sincronización global lenta, propia del sueño, la fatiga o la desconexión, y de 8 Hz en adelante un procesamiento local más rápido, propio de la vigilia y la atención.

Según cómo se origina la señal se distinguen tres paradigmas. En el EEG espontáneo o inducido no hay un estímulo con tiempo marcado y se comparan potencias por banda, como en este laboratorio. En los potenciales relacionados a eventos aparece un pico de voltaje unos 300 ms después de un estímulo esperado, como la onda P300. En los potenciales evocados visuales de estado estacionario la corteza occipital oscila a la frecuencia de un estímulo que parpadea y a sus armónicos.

### 4. Artefactos y filtrado

| Artefacto | Origen | Frecuencia y forma |
|---|---|---|
| Ocular | El ojo es un dipolo, con la córnea positiva y la retina negativa | 0.5 a 5 Hz, pulsos de más de 500 µV en Fp1 y Fp2 que imitan a delta |
| Muscular | Músculos frontal, temporal y masetero | 20 a 200 Hz, ráfagas que tapan beta y gamma; masticar genera actividad de 20 a 100 Hz |
| Cardíaco | Complejo QRS o un electrodo sobre una arteria | Cerca de 1 a 1.5 Hz, espigas periódicas |
| Red eléctrica | Acoplamiento de cables y enchufes | 60 Hz en el Perú y 50 Hz en Europa, una sinusoide constante |

El filtrado básico combina un pasa altas de 0.5 o 1 Hz, que quita la deriva de línea base, un pasa bajas de 40 o 45 Hz, que recorta el ruido muscular y térmico, y un notch en la frecuencia de la red. En EEG se filtra con fase cero, hacia adelante y hacia atrás, para no desplazar los picos.

El muestreo impone un límite adicional. Con una frecuencia de muestreo Fs solo se representan frecuencias hasta Fs/2, la frecuencia de Nyquist. Una componente de frecuencia mayor no desaparece, sino que se pliega y aparece en otra frecuencia:

$$f_{alias} = \left| f - k \cdot F_s \right|$$

### 5. Referencias espaciales y normalización

Con varios canales, la referencia promedio común resta a cada electrodo el promedio de todos y cancela la interferencia que llega a todos a la vez:

$$V_i^{CAR}(t) = V_i(t) - \frac{1}{N}\sum_{j=1}^{N} V_j(t)$$

El Laplaciano superficial resta solo el promedio de los vecinos inmediatos y actúa como un pasa altas espacial que resalta las fuentes que están justo debajo del electrodo. Para comparar canales, sesiones o personas se normaliza con el z-score, que deja la señal con media 0 y desviación 1:

$$z(t) = \frac{x(t) - \mu}{\sigma}$$

Su ventaja es que elimina diferencias de ganancia o de contacto; su desventaja es que borra la amplitud absoluta, que también puede tener información fisiológica.

### 6. Análisis de componentes independientes

Un parpadeo oscila entre 1 y 4 Hz, igual que delta y theta, de modo que un filtro de frecuencia no puede quitarlo sin quitar también parte del cerebro. El análisis de componentes independientes resuelve el problema de la fiesta: con varios micrófonos que graban una mezcla de voces, recupera cada voz por separado. En el EEG los micrófonos son los electrodos y las voces son la actividad cerebral, los ojos, los músculos y la red eléctrica.

$$\mathbf{X} = \mathbf{A}\,\mathbf{S} \quad\Longrightarrow\quad \hat{\mathbf{S}} = \mathbf{W}\,\mathbf{X}, \qquad \mathbf{W} \approx \mathbf{A}^{-1}$$

ICA supone que las fuentes son estadísticamente independientes y no gaussianas, y necesita al menos tantos canales como fuentes. El algoritmo FastICA busca las direcciones más no gaussianas. La limpieza tiene tres pasos: descomponer en componentes, identificar las que son artefacto y reconstruir la señal sin ellas. Para identificarlas se usan la curtosis, alta en eventos aislados como parpadeos, la potencia sobre 20 Hz, alta en el músculo, y en EEG multicanal el mapa topográfico de cada componente. Como alternativa en tiempo real, ASR aplica PCA en ventanas cortas e interpola los tramos que superan un umbral.

Con un solo canal, ICA no puede aplicarse directamente. El método Wavelet-ICA de Castellanos y Makarov descompone la señal en sub-bandas wavelet que, sumadas, reconstruyen exactamente la original; esas sub-bandas se tratan como canales virtuales, se separan con ICA y en las componentes con artefactos solo se anulan los coeficientes atípicamente grandes.

### 7. Densidad espectral de potencia y método de Welch

La densidad espectral de potencia indica cuánta potencia tiene la señal en cada frecuencia. Una sola FFT de todo el registro no sirve, porque en una señal aleatoria la varianza del estimador no disminuye con más datos y aparecen picos falsos. El método de Welch corta la señal en segmentos solapados, aplica a cada uno una ventana de Hann o Hamming, calcula su periodograma y promedia todos los periodogramas. La potencia de una banda es el área bajo la densidad espectral dentro de sus límites, y la potencia relativa la divide entre la potencia total:

$$P_\alpha = \int_{8}^{13} P(f)\,df \qquad RP_\alpha = \frac{P_\alpha}{P_\delta + P_\theta + P_\alpha + P_\beta + P_\gamma}$$

En el espectro, un ritmo cerebral aparece como una loma ancha de 1 a 3 Hz, porque su frecuencia fluctúa, mientras que una interferencia aparece como una línea muy angosta y alta en una sola frecuencia.

### 8. Extracción de características

Extraer características comprime miles de muestras en pocos números con significado. Se agrupan en cinco familias: tiempo, con la varianza, los cruces por cero y los parámetros de Hjorth; frecuencia, con la potencia absoluta y relativa por banda y cocientes como theta sobre beta; tiempo-frecuencia, con wavelets; espacio o red, con CSP y medidas de conectividad; y no lineales, con entropía y dimensión fractal.

Los parámetros de Hjorth usan solo varianzas y derivadas. La actividad es la potencia total, la movilidad estima la frecuencia media y la complejidad vale 1 para una sinusoide pura y aumenta con formas irregulares:

$$\text{Actividad} = \mathrm{var}(x), \qquad \text{Movilidad} = \sqrt{\frac{\mathrm{var}(x')}{\mathrm{var}(x)}}, \qquad \text{Complejidad} = \frac{\text{Movilidad}(x')}{\text{Movilidad}(x)}$$

La entropía espectral mide qué tan repartida está la potencia: vale 1 si la potencia se reparte por igual en todas las frecuencias y es baja si se concentra en una banda. El cociente theta sobre beta se asocia a la atención y el cociente de theta más alfa sobre beta a la fatiga.

### 9. Clasificación

Las características alimentan un clasificador. En imaginación motora, CSP combina los electrodos en canales virtuales cuya varianza es máxima para una clase y mínima para la otra, y su versión por bancos de filtros lo aplica en varias sub-bandas. La geometría Riemanniana clasifica directamente las matrices de covarianza, y redes como EEGNet aprenden filtros temporales y espaciales a partir de la señal. Cuando los datos son pocos, como en este laboratorio, se usan clasificadores clásicos como árboles de decisión, regresión logística, Random Forest, KNN y SVM.

Las épocas vecinas de un mismo registro son casi iguales, de modo que si unas van a entrenamiento y otras a prueba el resultado se infla. Para evitarlo se agrupan en bloques de tiempo y cada bloque va entero a uno de los dos lados. Además, un resultado alto solo tiene valor si no se explica por una variable de confusión, es decir, un factor ajeno al fenómeno estudiado que cambia junto con las clases.

## METODOLOGÍA

### 10. Registros y montaje

| Parámetro | Valor |
|---|---|
| Equipo | BITalino (r)evolution, dos dispositivos terminados en 78:F6 y 2A:08 |
| Sensor | EEG; la cabecera lo identifica como EEGBITREV |
| Frecuencia de muestreo | 100 Hz, con frecuencia de Nyquist de 50 Hz |
| Resolución del conversor | 10 bits |
| Ganancia del sensor | 41 782 |
| Rango medible | ±39.5 µV, con 0.077 µV por cuenta |
| Montaje | Un canal: Fp1 positivo, Fp2 negativo y referencia en O2 |
| Registros | 7 archivos de un mismo participante |

| Hora | Registro | Condición | Equipo | Duración |
|---|---|---|---|---|
| 15:28:23 | Basal1 | Reposo con ojos cerrados y cubiertos | 78:F6 | 70.8 s |
| 15:35:00 | ojos_abiertos | Ojos abiertos con la mirada fija en un punto | 78:F6 | 63.1 s |
| 15:36:27 | basal2 | Reposo con ojos cerrados después de abrir los ojos | 78:F6 | 33.3 s |
| 15:45:50 | parpadeo_masticacion | Parpadeo rápido y masticación continua | 2A:08 | 84.2 s |
| 15:47:33 | basal3 | Reposo con ojos cerrados después de los artefactos | 2A:08 | 32.2 s |
| 15:49:20 | musica_relajante | Ojos cerrados escuchando música relajante | 2A:08 | 61.5 s |
| 15:51:07 | musica_estresante | Ojos cerrados escuchando música estresante | 2A:08 | 60.9 s |

### 11. Procesamiento

El procesamiento se realizó en Python sobre Google Colab con NumPy, pandas, SciPy, Matplotlib, PyWavelets y scikit-learn. La Figura 2 resume el flujo: en la Parte A se revisaron los siete registros y en la Parte B se aplicó la cadena de tratamiento de la clase.

<div align="center">

<img src="../../Resources/Lab12_EEG_flujo.png" width="900" alt="Flujo de procesamiento del laboratorio">

Figura 2. Flujo de procesamiento del laboratorio.

</div>

#### Lectura y conversión a microvoltios

La función de lectura toma de la cabecera la frecuencia de muestreo, la resolución, el dispositivo y la hora, y convierte las cuentas del conversor con la fórmula del sensor EEG de BITalino, con VCC igual a 3.3 V, ganancia de 41 782 y n igual a 10 bits:

$$EEG_{\mu V} = \frac{\left(\dfrac{ADC}{2^{n}} - \dfrac{1}{2}\right) V_{CC}}{G_{EEG}} \times 10^{6}$$

En estos registros el conversor alcanza como máximo 1018 y no 1023, así que se contaron como saturadas las muestras en 0 o mayores o iguales a 1018. Los saltos del contador nSeq indicaron los paquetes perdidos.

```python
def leer_eeg(ruta):
    meta = leer_cabecera(ruta)
    columnas, sensores, etiquetas = meta["column"], meta.get("sensor", []), meta.get("label", [])
    canal = next((e for s, e in zip(sensores, etiquetas) if "EEG" in s.upper()), etiquetas[0])
    idx = columnas.index(canal)
    n_bits = meta["resolution"][idx]
    datos = pd.read_csv(ruta, sep=r"\s+", comment="#", header=None).iloc[:, :len(columnas)]
    adc = datos.iloc[:, idx].to_numpy(dtype=float)
    nseq = datos.iloc[:, 0].to_numpy(dtype=int)
    saturada = (adc <= 0) | (adc >= 2**n_bits - 6)
    return {"eeg_uV": ((adc / 2**n_bits) - 0.5) * 3.3 / 41782 * 1e6, "fs": int(meta["sampling rate"]),
            "saturada": saturada, "dispositivo": str(meta.get("device name", "-"))[-5:],
            "perdidos": int(np.sum((np.diff(nseq) % 16) != 1))}
```

#### Espectro y control de calidad

La densidad espectral de potencia se estimó con Welch en segmentos de 400 muestras. Para medir la interferencia de la red se calculó cuántas veces la potencia en 40 Hz supera la mediana de sus frecuencias vecinas. Además, un detector buscó líneas angostas que sobresalieran más de 100 veces sobre su entorno y concentraran al menos el 4 % de la potencia entre 1 y 45 Hz. Con estos datos cada archivo se clasificó como bueno, por revisar si tenía interferencias o menos de 1 % de saturación, o problemático si tenía 1 % o más de muestras saturadas.

A partir de la revisión se tomaron cuatro decisiones: recortar los primeros 4 s de cada registro, aplicar un notch en 40 Hz, aplicar un notch angosto en cada línea de interferencia detectada en su propio archivo y rechazar toda época con al menos una muestra saturada.

#### Filtrado

Se aplicó un pasa banda Butterworth de orden 4 entre 1 y 45 Hz, un notch en 40 Hz con factor de calidad 20 y notches angostos con factor de calidad 30 en cada línea detectada, todos con fase cero.

```python
def filtrar_eeg(x, fs=FS, notch=NOTCH_HZ, lineas=()):
    sos = signal.butter(4, [1, 45], btype="bandpass", fs=fs, output="sos")
    y = signal.sosfiltfilt(sos, x - np.mean(x))
    if notch and notch < fs / 2:
        b, a = signal.iirnotch(notch, 20, fs=fs)
        y = signal.filtfilt(b, a, y)
    for f0 in lineas:
        if notch is None or abs(f0 - notch) > 1:
            b, a = signal.iirnotch(f0, 30, fs=fs)
            y = signal.filtfilt(b, a, y)
    return y
```

#### Ritmos cerebrales

Se usaron las bandas delta de 1 a 4 Hz, theta de 4 a 8 Hz, alfa de 8 a 13 Hz, beta de 13 a 30 Hz y gamma de 30 a 45 Hz. La potencia de cada banda se obtuvo sumando la densidad espectral dentro de sus límites, y la potencia relativa dividiéndola entre la potencia de 1 a 45 Hz, sin las muestras saturadas.

#### Wavelet-ICA

Antes de los datos reales se probó FastICA con tres fuentes simuladas, una alfa de 10 Hz, parpadeos y ráfagas musculares, mezcladas en tres electrodos. Para el canal real, la señal filtrada se descompuso con un análisis multirresolución estacionario con la wavelet sym4 en cinco niveles, lo que da seis sub-bandas: D1 de 25 a 50 Hz, D2 de 12.5 a 25 Hz, D3 de 6.25 a 12.5 Hz, D4 de 3.1 a 6.25 Hz, D5 de 1.6 a 3.1 Hz y A5 de 0 a 1.6 Hz. FastICA separó seis componentes. Una componente con más del 40 % de su potencia entre 38 y 42 Hz se consideró interferencia de red y se eliminó; una con curtosis mayor que 6 se consideró con transitorios y se corrigió anulando los coeficientes wavelet db4 mayores que cuatro desviaciones robustas. El artefacto estimado se restó a la señal solo dentro de la banda de 1 a 45 Hz.

```python
def ica_un_canal(x, kurt_umbral=6, linea_umbral=0.4):
    V = subbandas_wavelet(x)
    ica = FastICA(n_components=V.shape[0], whiten="unit-variance", random_state=0, max_iter=3000)
    S = ica.fit_transform(V.T)
    metr = pd.DataFrame([metricas_componente(S[:, k]) for k in range(S.shape[1])])
    es_red = metr["fracción 38–42 Hz"] > linea_umbral
    es_trans = (metr["curtosis"] > kurt_umbral) & ~es_red
    S_limpio = S.copy()
    for k in range(S.shape[1]):
        if es_red[k]:
            S_limpio[:, k] = 0
        elif es_trans[k]:
            S_limpio[:, k] = quitar_transitorios(S[:, k])
    artefacto = (ica.inverse_transform(S) - ica.inverse_transform(S_limpio)).sum(axis=1)
    sos = signal.butter(4, [1, 45], btype="bandpass", fs=FS, output="sos")
    return x - signal.sosfiltfilt(sos, artefacto)
```

#### Épocas y características

Cada registro limpio se cortó en épocas de 2 s sin solapamiento, con una resolución en frecuencia de 0.5 Hz, y se descartaron las épocas con alguna muestra saturada. La normalización con z-score quedó desactivada; las características se escalaron dentro de cada clasificador. Cada época se describió con 22 características.

| Familia | Características |
|---|---|
| Potencia por banda | Potencia absoluta en logaritmo de µV² y potencia relativa de delta, theta, alfa, beta y gamma |
| Cocientes | theta_beta y alfa_beta |
| Espectrales | Frecuencia pico, frecuencia bajo la cual está el 90 % de la potencia y entropía espectral |
| Hjorth | Actividad en logaritmo, movilidad y complejidad |
| Estadísticas | Desviación estándar, asimetría, curtosis y amplitud pico a pico |

#### Clasificación

Se compararon un árbol de decisión de profundidad 5, regresión logística, Random Forest de 200 árboles, KNN con cinco vecinos y SVM con kernel RBF, cada uno precedido por un escalado estándar. Las épocas se agruparon en bloques de 10 s de cada archivo y se validó con StratifiedGroupKFold en cinco pliegues, con exactitud y F1 macro como métricas. Finalmente, con las mismas características se intentó predecir el dispositivo en lugar de la condición.

```python
def esquema_validacion(tabla, objetivo="clase"):
    grupos = (tabla["archivo"] + "_b" + (tabla["t"] // 10).astype(int).astype(str)).to_numpy()
    n = int(min(5, tabla.assign(g=grupos).groupby(objetivo)["g"].nunique().min()))
    return StratifiedGroupKFold(n_splits=n, shuffle=True, random_state=0), grupos, n
```

## RESULTADOS

### 1. Registros y calidad de la adquisición

Los siete archivos tienen una frecuencia de muestreo de 100 Hz, duran entre 32.2 y 84.2 s y no presentan paquetes perdidos. Los tres primeros se grabaron con el dispositivo 78:F6 y los cuatro últimos con el 2A:08.

<div align="center">

<img src="../../Resources/Lab12_EEG_senales.png" width="900" alt="Diez segundos de cada registro sin filtrar">

Figura 3. Diez segundos de cada registro sin filtrar. Las líneas punteadas marcan el rango del sensor de ±39.5 µV.

</div>

<div align="center">

<img src="../../Resources/Lab12_EEG_espectro40.png" width="900" alt="Espectro de la señal cruda y pico de 40 Hz">

Figura 4. Densidad espectral de la señal cruda y cuántas veces sobresale el pico de 40 Hz en cada registro.

</div>

| Registro | Equipo | Saturación | Pico en 40 Hz, veces | Otras líneas | Desviación estándar | Curtosis | Estado |
|---|---|---|---|---|---|---|---|
| Basal1 | 78:F6 | 0.00 % | 1.7 | 4.6 y 25.0 Hz | 1.28 µV | 0.1 | Revisar |
| ojos_abiertos | 78:F6 | 3.15 % | 0.6 | 4.6, 9.15 y 25.0 Hz | 8.21 µV | 15.5 | Problemático |
| basal2 | 78:F6 | 0.00 % | 1.4 | 4.6, 9.15 y 25.0 Hz | 2.43 µV | 0.1 | Revisar |
| parpadeo_masticacion | 2A:08 | 2.63 % | 44.7 | Ninguna | 14.17 µV | 0.6 | Problemático |
| basal3 | 2A:08 | 0.00 % | 403.3 | Ninguna | 6.63 µV | 0.3 | Revisar |
| musica_relajante | 2A:08 | 0.18 % | 315.1 | Ninguna | 8.09 µV | 1.8 | Revisar |
| musica_estresante | 2A:08 | 1.00 % | 50.0 | Ninguna | 11.15 µV | 1.8 | Problemático |

Los cuatro registros del equipo 2A:08 tienen un pico angosto en 40 Hz que concentra hasta el 38.0 % de la potencia en basal3, mientras que los del 78:F6 tienen líneas en 4.6 Hz, que llega al 24.0 % de la potencia de Basal1, en 9.15 Hz y en 25 Hz. Ningún archivo quedó en buen estado.

### 2. Filtrado

<div align="center">

<img src="../../Resources/Lab12_EEG_filtrado.png" width="900" alt="Efecto del filtrado en basal3">

Figura 5. Señal cruda y filtrada de basal3, el registro con mayor interferencia, en el tiempo y en la frecuencia.

</div>

Tras el filtrado desaparece el pico de 40 Hz y cae la potencia por debajo de 1 Hz, mientras que entre 1 y 38 Hz los espectros crudo y filtrado casi coinciden. En el tiempo, la oscilación rápida superpuesta desaparece.

### 3. Ritmos cerebrales

<div align="center">

<img src="../../Resources/Lab12_EEG_bandas_tiempo.png" width="900" alt="Bandas en el tiempo de basal2">

Figura 6. Cinco segundos de basal2 filtrado y su descomposición en las cinco bandas.

</div>

<div align="center">

<img src="../../Resources/Lab12_EEG_potencia_relativa.png" width="850" alt="Potencia relativa por banda en cada registro">

Figura 7. Potencia relativa de cada banda en los siete registros.

</div>

| Registro | Delta | Theta | Alfa | Beta | Gamma |
|---|---|---|---|---|---|
| Basal1 | 29.9 % | 13.3 % | 11.0 % | 26.9 % | 18.7 % |
| ojos_abiertos | 7.4 % | 12.8 % | 13.4 % | 43.1 % | 23.1 % |
| basal2 | 6.0 % | 10.5 % | 13.4 % | 47.0 % | 22.9 % |
| parpadeo_masticacion | 42.4 % | 15.6 % | 8.3 % | 23.7 % | 10.0 % |
| basal3 | 38.0 % | 26.3 % | 16.8 % | 15.3 % | 3.6 % |
| musica_relajante | 49.1 % | 18.4 % | 13.5 % | 13.7 % | 5.3 % |
| musica_estresante | 71.0 % | 13.8 % | 6.6 % | 7.0 % | 1.6 % |

La alfa no domina en ningún registro. Delta domina en los cuatro registros del equipo 2A:08 y en Basal1, y beta en ojos_abiertos y basal2.

### 4. Wavelet-ICA

<div align="center">

<img src="../../Resources/Lab12_EEG_ica_demo.png" width="900" alt="Demostración de ICA con señales simuladas">

Figura 8. Demostración con fuentes simuladas: fuentes reales, mezclas en tres electrodos y componentes recuperadas por ICA.

</div>

Con las señales simuladas ICA recuperó las tres fuentes, aunque con otro orden y otro signo, y la curtosis y la potencia sobre 20 Hz permitieron reconocer el parpadeo y el músculo.

<div align="center">

<img src="../../Resources/Lab12_EEG_wica.png" width="900" alt="Wavelet-ICA paso a paso en parpadeo y masticación">

Figura 9. Sub-bandas wavelet y componentes ICA de parpadeo_masticacion; en rojo la componente tratada como artefacto.

</div>

| Componente | Sub-banda dominante | Curtosis | Potencia sobre 20 Hz | Varianza de la señal | Acción |
|---|---|---|---|---|---|
| IC0 | D4 | 3.501 | 0.1 % | 29.4 % | Conservar |
| IC1 | D2 | 0.920 | 38.7 % | 2.6 % | Conservar |
| IC2 | A5 | 1.303 | 0.0 % | 1.4 % | Conservar |
| IC3 | D1 | 2.345 | 95.9 % | 20.2 % | Conservar |
| IC4 | D5 | 2.664 | 0.0 % | 20.4 % | Conservar |
| IC5 | D3 | 7.235 | 0.2 % | 26.0 % | Corregir |

<div align="center">

<img src="../../Resources/Lab12_EEG_ica_antes_despues.png" width="900" alt="Parpadeo y masticación antes y después de ICA">

Figura 10. parpadeo_masticacion antes y después de Wavelet-ICA, en el tiempo y en la frecuencia.

</div>

| Registro | Componente tratada | Curtosis | Varianza eliminada |
|---|---|---|---|
| Basal1 | Ninguna | | 0.0 % |
| ojos_abiertos | IC1, corregida | 24.0 | 0.2 % |
| basal2 | IC1, corregida | 34.8 | 0.6 % |
| parpadeo_masticacion | IC5, corregida | 7.2 | 5.8 % |
| basal3 | Ninguna | | 0.0 % |
| musica_relajante | IC3, corregida | 103.6 | 6.3 % |
| musica_estresante | Ninguna | | 0.0 % |

Ninguna componente se eliminó como red, porque el notch de 40 Hz ya había quitado la interferencia, y solo se corrigieron transitorios en cuatro registros.

### 5. Épocas y características

| Registro | Épocas totales | Épocas válidas | Rechazadas |
|---|---|---|---|
| Basal1 | 33 | 33 | 0 |
| ojos_abiertos | 29 | 29 | 0 |
| basal2 | 14 | 14 | 0 |
| parpadeo_masticacion | 40 | 21 | 19 |
| basal3 | 14 | 14 | 0 |
| musica_relajante | 28 | 25 | 3 |
| musica_estresante | 28 | 23 | 5 |

La tabla final tiene 159 épocas por 22 características: 61 de basal, 29 de ojos abiertos, 21 de parpadeo y masticación, 25 de música relajante y 23 de música estresante.

<div align="center">

<img src="../../Resources/Lab12_EEG_caracteristicas.png" width="900" alt="Potencia relativa media y distribución de características por condición">

Figura 11. Potencia relativa media por condición y distribución estandarizada de siete características.

</div>

| Característica | Basal | Ojos abiertos | Parpadeo y masticación | Música relajante | Música estresante |
|---|---|---|---|---|---|
| Delta relativa | 24.5 % | 6.3 % | 30.1 % | 39.0 % | 56.7 % |
| Beta relativa | 29.8 % | 43.8 % | 31.8 % | 19.2 % | 12.2 % |
| Frecuencia pico | 7.49 Hz | 13.41 Hz | 3.64 Hz | 2.66 Hz | 1.72 Hz |
| Entropía espectral | 0.827 | 0.891 | 0.818 | 0.751 | 0.665 |
| Movilidad de Hjorth | 1.005 | 1.214 | 0.976 | 0.693 | 0.519 |
| Desviación estándar | 1.86 µV | 2.10 µV | 8.65 µV | 4.61 µV | 6.17 µV |

### 6. Clasificación

Con 159 épocas, 39 bloques y cinco pliegues, el azar para cinco clases corresponde a un F1 de 0.20.

| Modelo | Exactitud | F1 macro | Variación del F1 | F1 macro para el dispositivo |
|---|---|---|---|---|
| Árbol de decisión | 0.618 | 0.563 | ±0.073 | 0.953 |
| Regresión logística | 0.672 | 0.633 | ±0.031 | 1.000 |
| Random Forest | 0.693 | 0.647 | ±0.044 | 0.995 |
| KNN | 0.648 | 0.600 | ±0.081 | 1.000 |
| SVM | 0.716 | 0.679 | ±0.078 | 0.995 |

<div align="center">

<img src="../../Resources/Lab12_EEG_clasificacion.png" width="900" alt="Matriz de confusión de SVM e importancia de características de Random Forest">

Figura 12. Matriz de confusión de SVM y las diez características más importantes para Random Forest.

</div>

| Registro | Equipo | basal | ojos abiertos | parpadeo | música relajante | música estresante |
|---|---|---|---|---|---|---|
| Basal1 | 78:F6 | 33 | 0 | 0 | 0 | 0 |
| basal2 | 78:F6 | 0 | 14 | 0 | 0 | 0 |
| basal3 | 2A:08 | 1 | 0 | 0 | 10 | 3 |
| ojos_abiertos | 78:F6 | 0 | 29 | 0 | 0 | 0 |
| parpadeo_masticacion | 2A:08 | 0 | 0 | 18 | 2 | 1 |
| musica_relajante | 2A:08 | 2 | 0 | 0 | 20 | 3 |
| musica_estresante | 2A:08 | 1 | 0 | 0 | 9 | 13 |

La tabla desglosa por archivo las predicciones de SVM. Las épocas de basal se reparten de forma desigual entre equipos, 47 con 78:F6 y 14 con 2A:08, mientras que ojos abiertos solo se grabó con 78:F6 y parpadeo y las dos músicas solo con 2A:08.

### 7. Síntesis de resultados

| Etapa | Resultado principal |
|---|---|
| Calidad | Sin paquetes perdidos; saturación de hasta 3.15 %; pico de 40 Hz de hasta 403.3 veces en 2A:08 y líneas de 4.6, 9.15 y 25 Hz en 78:F6 |
| Filtrado | El notch de 40 Hz y los notches angostos quitan las interferencias sin alterar el espectro entre 1 y 38 Hz |
| Ritmos | La alfa queda entre 6.6 % y 16.8 %; delta domina en 2A:08 y beta en ojos_abiertos y basal2 |
| Wavelet-ICA | Corrige transitorios en cuatro registros y elimina como máximo el 6.3 % de la varianza |
| Características | 159 épocas por 22 características; separan mejor la delta y la beta relativas, la entropía y la movilidad |
| Clasificación | Mejor F1 de 0.679 con SVM, pero el dispositivo se predice con F1 de 0.953 a 1.000 |

## PREGUNTAS

### P1. ¿En qué orden se hicieron las grabaciones? ¿Coincide con el protocolo?

El orden fue Basal1 a las 15:28:23, ojos_abiertos a las 15:35:00, basal2 a las 15:36:27, parpadeo_masticacion a las 15:45:50, basal3 a las 15:47:33, música relajante a las 15:49:20 y música estresante a las 15:51:07. Coincide con el protocolo: reposo, ojos abiertos, reposo posterior, artefactos provocados, reposo posterior y las dos músicas.

### P2. ¿Se usó siempre el mismo BITalino?

No. Los tres primeros registros se grabaron con el dispositivo terminado en 78:F6 y los cuatro últimos con el terminado en 2A:08; el cambio ocurrió entre las 15:36 y las 15:45.

### P3. ¿Qué archivos tienen saturación? ¿Está repartida o concentrada?

ojos_abiertos tiene 3.15 % de muestras saturadas, todas en los segundos 0 a 3, al inicio de la grabación. parpadeo_masticacion tiene 2.63 %, repartida a lo largo de todo el registro y coincidente con los artefactos provocados. música estresante tiene 1.00 %, en los segundos 1, 2, 8, 31, 35 y 55 a 60, y música relajante 0.18 %, en los segundos 42, 45 y 55. Los tres registros basales no tienen ninguna muestra saturada.

### P4. Con una frecuencia de muestreo de 100 Hz, ¿hasta qué frecuencia se puede analizar? ¿Qué pasa con gamma?

Solo hasta 50 Hz, la frecuencia de Nyquist. Con el pasa banda hasta 45 Hz, gamma solo se observa entre 30 y 45 Hz y no en su rango completo; además, la interferencia de la red cae en 40 Hz, dentro de esa banda.

### P5. ¿Qué registros tienen mayor amplitud? ¿Cuáles tocan el rango del sensor?

De menor a mayor desviación estándar están Basal1 con 1.28 µV, basal2 con 2.43 µV, basal3 con 6.63 µV, música relajante con 8.09 µV, ojos_abiertos con 8.21 µV, inflada por la saturación inicial, música estresante con 11.15 µV y parpadeo_masticacion con 14.17 µV. Este último toca repetidamente los límites de ±39.5 µV. En general, los registros del equipo 2A:08 tienen más amplitud que los del 78:F6.

### P6. En parpadeo_masticacion, ¿se distinguen los parpadeos y la masticación?

Sí. Se ven ondas lentas y grandes que llegan al límite del sensor, compatibles con parpadeos, y entre ellas una actividad rápida superpuesta, compatible con la masticación.

### P7. ¿Qué archivos tienen un pico grande en 40 Hz? ¿Qué tienen en común?

basal3, con 403.3 veces sobre sus vecinas, música relajante con 315.1, música estresante con 50.0 y parpadeo_masticacion con 44.7. Todos se grabaron con el dispositivo 2A:08; los registros del 78:F6 quedan entre 0.6 y 1.7 veces.

### P8. ¿De dónde viene ese pico? ¿Qué notch se debe usar, de 60 Hz o de 40 Hz?

Es la red eléctrica de 60 Hz plegada por el muestreo a 100 Hz, ya que |60 − 100| = 40 Hz. Se debe usar un notch en 40 Hz; uno en 60 Hz es imposible, porque esa frecuencia está por encima de Nyquist y ya no existe en la señal muestreada.

### P9. ¿Qué otras líneas angostas se encontraron? ¿Qué pasaría si no se quitan?

Solo aparecen en el dispositivo 78:F6. La de 4.6 Hz concentra el 24.0 % de la potencia de Basal1, el 13.3 % de basal2 y el 12.2 % de ojos_abiertos; la de 9.15 Hz, el 6.1 % de ojos_abiertos y el 5.9 % de basal2; y la de 25 Hz, el 13.7 % de Basal1, el 6.3 % de ojos_abiertos y el 4.0 % de basal2. Caen en theta, alfa y beta, pero ocupan una sola frecuencia y sobresalen más de 100 veces, así que no son ritmos cerebrales. Si no se quitan, inflan artificialmente esas bandas.

### P10. ¿Qué archivos quedaron como problemáticos y cuáles por revisar? ¿Por qué?

Quedaron como problemáticos ojos_abiertos, parpadeo_masticacion y música estresante, por tener 1 % o más de muestras saturadas. Quedaron por revisar Basal1 y basal2 por las líneas de interferencia, basal3 por el pico de 40 Hz de 403.3 veces y música relajante por el pico de 40 Hz y su 0.18 % de saturación. Ningún archivo quedó en buen estado.

### P11. ¿Qué archivo tiene la curtosis más alta y por qué?

ojos_abiertos, con 15.5. No se debe a tener los ojos abiertos, sino a que toda su saturación ocurre en los primeros 3 s: unos pocos valores extremos al inicio elevan mucho la curtosis. Por eso se recortaron los primeros 4 s de cada registro.

### P12. ¿Qué conclusiones se obtienen sobre la calidad de los datos? ¿Por qué es un problema usar dos dispositivos?

Ningún registro es perfecto, pero todos son utilizables si se recortan los primeros 4 s, se filtran las interferencias y se rechazan las épocas saturadas, lo que afecta sobre todo a parpadeo_masticacion. El problema es que las condiciones no están repartidas entre los equipos: ojos abiertos solo se grabó con 78:F6, parpadeo y las dos músicas solo con 2A:08 y basal con ambos. Como cada equipo deja su propia huella, con la interferencia de 40 Hz en uno, las líneas de 4.6 y 25 Hz en el otro y distinta amplitud, una diferencia entre condiciones puede deberse al equipo y no al cerebro.

### P13. ¿Qué banda domina en los registros basales? ¿Es la alfa?

No. En Basal1 domina delta con 29.9 %, seguida de beta con 26.9 %; en basal2 domina beta con 47.0 %; y en basal3 delta con 38.0 %. La alfa queda entre 11.0 % y 16.8 % en los tres, así que no se observa el patrón clásico de alfa dominante con los ojos cerrados.

### P14. Comparando Basal1 con ojos_abiertos, ¿disminuye la alfa? ¿Qué banda cambia más?

No disminuye: pasa de 11.0 % en Basal1 a 13.4 % en ojos_abiertos, igual que basal2, de modo que no se observa el bloqueo alfa. Lo que más cambia es delta, que baja de 29.9 % a 7.4 %, y beta, que sube de 26.9 % a 43.1 %, lo que es compatible con un mayor estado de alerta.

### P15. ¿Cómo influye que los electrodos estén en Fp1 y Fp2?

La alfa de reposo se genera sobre todo en la corteza occipital y parietal. Un canal bipolar entre Fp1 y Fp2 está lejos de esa zona y además resta dos puntos casi simétricos, lo que atenúa la actividad común a ambos. Por eso la alfa se ve poco, mientras que la región frontal es más sensible a los movimientos oculares y a los músculos de la frente.

### P16. En parpadeo_masticacion, ¿qué componente se trató como artefacto y por qué? ¿Qué muestra?

Solo la componente IC5, porque su curtosis de 7.235 supera el umbral de 6. Su sub-banda dominante es D3, de 6.25 a 12.5 Hz, y aporta el 26.0 % de la varianza. Muestra una oscilación casi continua con picos bruscos aislados que coinciden con los eventos grandes de la señal; la corrección recortó solo esos picos y conservó el resto, por lo que corresponden más a saltos bruscos que a parpadeos lentos.

### P17. ¿Bajó la potencia en delta y por encima de 20 Hz? ¿Por qué es difícil separar un parpadeo rítmico con un solo canal?

No de forma apreciable. Los espectros antes y después casi coinciden y la varianza eliminada fue de 5.8 %. Las componentes lentas D5 y A5, donde estarían los parpadeos, y la componente de D1, con el 95.9 % de su potencia sobre 20 Hz, donde estaría la masticación, tienen curtosis bajas de 2.664, 1.303 y 2.345 y se conservaron. Un parpadeo continuo y rítmico no es un evento aislado, su distribución no es picuda y se superpone en frecuencia con delta y theta; con un solo canal no existe información espacial, como el mapa topográfico, para distinguir el ojo del cerebro.

### P18. En los registros basales, ¿el ICA modificó mucho la señal?

Muy poco, como se esperaba. En Basal1 y basal3 no se trató ninguna componente y la varianza eliminada fue de 0.0 %; en basal2 se corrigió una componente con curtosis de 34.8 y se eliminó el 0.6 %. En un registro limpio, el ICA no debe modificar la señal.

### P19. ¿Qué condición tiene más potencia delta? ¿Cuál tiene la entropía espectral más alta?

Música estresante tiene más delta, con 56.7 % en promedio por época, seguida de música relajante con 39.0 %. Ojos abiertos tiene la entropía espectral más alta, 0.891, porque su potencia está más repartida, con mucha beta y gamma.

### P20. ¿Qué características separan mejor las condiciones?

La delta relativa, baja en ojos abiertos con 6.3 % y alta en las músicas; la beta relativa, alta en ojos abiertos con 43.8 % y baja en música estresante con 12.2 %; y la entropía y la movilidad de Hjorth, mucho menores en las músicas, sobre todo en la estresante, con 0.665 y 0.519. La curtosis casi no separa ninguna condición.

### P21. ¿Qué modelo obtuvo el mejor F1? ¿Qué condiciones se confunden más?

SVM, con un F1 macro de 0.679 ± 0.078 y una exactitud de 0.716, frente a un azar de 0.20; le siguen Random Forest con 0.647 y regresión logística con 0.633. Ojos abiertos se reconoce sin errores, 29 de 29, y parpadeo casi siempre, 18 de 21. Las confusiones principales son basal predicha como ojos abiertos en 14 épocas, basal predicha como música relajante en 10 y música estresante predicha como relajante en 9.

### P22. ¿Qué características usó más Random Forest? ¿Tienen sentido fisiológico o reflejan diferencias técnicas?

Las más importantes fueron la desviación estándar, la actividad de Hjorth, la potencia absoluta de beta y de gamma y la movilidad de Hjorth, seguidas de la amplitud pico a pico. Casi todas miden amplitud absoluta. Tienen una parte fisiológica, como la gran amplitud de los artefactos de parpadeo, pero también reflejan diferencias técnicas de ganancia, contacto de los electrodos y nivel de ruido de cada equipo.

### P23. ¿Qué tan bien se predice el dispositivo? ¿Qué implica para la clasificación?

Casi perfecto, con un F1 de 0.953 a 1.000 según el modelo. Ojos abiertos solo existe en el equipo 78:F6, y parpadeo y las dos músicas solo en el 2A:08. El desglose por archivo lo confirma: Basal1 acierta 33 de 33, pero las 14 épocas de basal2, grabado con el mismo equipo que ojos abiertos, se predicen como ojos abiertos, y de las 14 de basal3, grabado con el equipo de las músicas, solo una sale como basal. Buena parte de lo que aprende el modelo es qué equipo se usó, así que el F1 de 0.679 no puede interpretarse como capacidad de reconocer estados cerebrales.

## CONCLUSIONES

Revisar los datos antes de procesarlos fue decisivo. La revisión mostró que la red eléctrica de 60 Hz aparece en 40 Hz por el muestreo a 100 Hz, que el equipo 78:F6 tiene líneas de interferencia en 4.6, 9.15 y 25 Hz que podrían confundirse con ritmos cerebrales, que tres registros superan el 1 % de saturación y que se usaron dos dispositivos distintos. El recorte inicial, el notch en 40 Hz, los notches angostos y el rechazo de épocas saturadas permitieron usar los siete registros.

Con el montaje frontal entre Fp1 y Fp2 no se observó alfa dominante ni bloqueo alfa al abrir los ojos, porque la alfa se genera lejos, en la región occipital. Sí aumentó la beta con los ojos abiertos, de 26.9 % a 43.1 % respecto de Basal1, y delta dominó en los registros del equipo 2A:08.

ICA separó correctamente las fuentes simuladas, pero con un solo canal su alcance es limitado. Wavelet-ICA corrigió transitorios bruscos en cuatro registros y eliminó como máximo el 6.3 % de la varianza, sin poder separar artefactos continuos como el parpadeo rítmico o la masticación, que se superponen a las bandas del EEG y que en el EEG multicanal se reconocen sobre todo por su distribución espacial.

Las 22 características resumieron cada época de 2 s, y la delta y la beta relativas, la entropía espectral y la movilidad de Hjorth fueron las que mejor separaron las condiciones. SVM alcanzó un F1 de 0.679, muy por encima del azar, pero el dispositivo se predijo con un F1 de hasta 1.000 y las características más usadas miden amplitud. El resultado no demuestra que el modelo reconozca estados cerebrales, sino que confirma que un buen número no basta sin descartar variables de confusión. Para próximas adquisiciones conviene usar un solo equipo en todas las condiciones, muestrear a 250 Hz o más para estudiar gamma y evitar el aliasing, y repetir cada condición varias veces.

## REFERENCIAS

- Meza, M. Procesamiento de señales EEG. Material de clase, Introducción a Señales Biomédicas, Universidad Peruana Cayetano Heredia, 2026.
- De La Cruz, L. Tratamiento de señal EEG. Material de clase, Introducción a Señales Biomédicas, Universidad Peruana Cayetano Heredia, 2026.
- Universidad Peruana Cayetano Heredia. Tratamiento de la señal EEG, ritmos cerebrales, filtro ICA y extracción de características. Guía de laboratorio, Introducción a Señales Biomédicas, 2026.
- MNE-Python. Removing muscle ICA components. Documentación de MNE-Python.
- Dharmaprani, D.; Nguyen, H. K.; Lewis, T. W.; DeLosAngeles, D.; Willoughby, J. O.; Pope, K. J. A comparison of independent component analysis algorithms and measures to discriminate between EEG and artifact components. Annual International Conference of the IEEE Engineering in Medicine and Biology Society, páginas 825 a 828, 2016.
- Hyvärinen, A.; Oja, E. Independent component analysis: algorithms and applications. Neural Networks, volumen 13, páginas 411 a 430, 2000.
- Castellanos, N. P.; Makarov, V. A. Recovering EEG brain signals: artifact suppression with wavelet enhanced independent component analysis. Journal of Neuroscience Methods, volumen 158, páginas 300 a 312, 2006.
- Hjorth, B. EEG analysis based on time domain properties. Electroencephalography and Clinical Neurophysiology, volumen 29, páginas 306 a 310, 1970.
- Welch, P. D. The use of fast Fourier transform for the estimation of power spectra. IEEE Transactions on Audio and Electroacoustics, volumen 15, páginas 70 a 73, 1967.
- Urigüen, J. A.; Garcia-Zapirain, B. EEG artifact removal: state-of-the-art and guidelines. Journal of Neural Engineering, volumen 12, artículo 031001, 2015.
- Lawhern, V. J.; Solon, A. J.; Waytowich, N. R.; Gordon, S. M.; Hung, C. P.; Lance, B. J. EEGNet: a compact convolutional neural network for EEG-based brain-computer interfaces. Journal of Neural Engineering, volumen 15, artículo 056013, 2018.
- Barachant, A.; Bonnet, S.; Congedo, M.; Jutten, C. Multiclass brain-computer interface classification by Riemannian geometry. IEEE Transactions on Biomedical Engineering, volumen 59, número 4, páginas 920 a 928, 2012.
- PLUX Wireless Biosignals. BITalino (r)evolution: electroencephalography EEG sensor datasheet.
