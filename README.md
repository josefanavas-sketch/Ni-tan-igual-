# NI TAN IGUAL

### Módulo interactivo para el espacio público

Módulo interactivo para el espacio público en el que dos transeúntes redibujan de memoria, a base del movimiento corporal, la obra de un artista nacional relacionado al arte callejero, y reciben un sticker con el resultado, difundiendo a los artistas.

---

## Acerca del proyecto

| Información | Detalle |
|:---|:---|
| **Grupo** | 02 |
| **Curso** | Taller 4: Problema y concepto, DIS09221_C07, 2026-2 |
| **Docentes** | Carolina Pino y Felipe Roa |
| **Ayudante** | Santiago Gaete |
| **Tema asignado** | Máquina y futuro |
| **Lugar asignado** | Paseo Ahumada |

##  Integrantes

| Nombre | GitHub | Rol |
|:---|:---|:---|
| Josefa Navas | josefanavas-sketch | Investigación y gráfica |
| Fernando Bazaes | usuario-github | Código y electrónica |
| Javiera Ortega | javieraortega-desing | Prototipo y construccion|
| Maura García | usuario-github | Prototipo  y construccion |

##  Entregables

- Video
- Ficha tabloide
- Código

---

# 1. MÁQUINA Y FUTURO

El dibujo que realiza la pareja a partir de la obra original nunca resulta idéntico a esta, donde cada una necesita de la otra para comenzar el dibujo, generando así una comunidad.

El concepto se expresa en tres decisiones:

- **Memoria:** La obra se muestra durante cinco segundos y luego se achica en un costado de la pantalla, por lo que busca generar un juego.
- **Comunidad:** Ambas personas dibujan sobre el mismo lienzo, de modo que el resultado no pertenece a ninguna por separado. Cada persona ve el puntero de la otra, de forma que necesitan ponerse de acuerdo para completar la obra.
- **Output:** El sticker presenta la obra conjunta junto a la original y el Instagram del artista, junto con un QR mostrado en pantalla que genera un sticker digital.

Bajo el concepto de «Máquina y futuro», el módulo funciona como una máquina que interrumpe el flujo continuo del paseo, como una forma de reinsertar lo que era antes el paseo: un espacio de comunidad bajo espacios recreativos.

Con este proyecto buscamos reinsertar el espacio de recreación por medio de los nuevos intereses de la comunidad.

---

# 2. DESCRIPCIÓN

Ni tan igual es un módulo de 1,80 m de alto y 70 cm de ancho con dos pantallas enfrentadas, una en cada cara.

Dos personas, una a cada lado, observan durante cinco segundos la obra de un artista nacional emergente y luego la reconstruyen de memoria sobre un lienzo compartido, controlado mediante gestos de las manos y sin contacto con el equipo.

Al finalizar, cada participante recibe un sticker impreso que contiene la obra conjunta, la obra original y el Instagram del artista. Además, un código QR permite descargar una versión digital para compartirla en historias de Instagram.

La experiencia dura como máximo cinco minutos.

**Objetivos de la experiencia:**

- Ofrecer una pausa en el trayecto.
- Generar un vínculo entre usuarios.
- Difundir el trabajo de artistas que circulan su obra mediante stickers.

---

# 3. IMPLEMENTACIÓN

La experiencia se desarrolla mediante las siguientes etapas:

### 3.1. Atracción

El movimiento de manos de quienes juegan atrae la atención de otros transeúntes.

### 3.2. Inicio

Una persona se ubica en cada cara del módulo. La experiencia comienza cuando ambas pantallas detectan a un participante.

Como referencia de distancia, se sitúan unas huellas de pisadas que indican dónde deben ubicarse los participantes.

### 3.3. Prueba de gestos

En la primera etapa se enseñan los controles:

| Gesto | Función |
|:---|:---|
| Mano abierta | Deja de dibujar |
| Pinza (pulgar e índice juntos) | Dibuja |
| Pulgar arriba | Confirma |

### 3.4. Memorización

La obra, seleccionada al azar, aparece en ambas pantallas durante cinco segundos y luego se reduce a un costado, junto a la guía de gestos.

### 3.5. Dibujo en conjunto

Ambas personas dibujan sobre el mismo lienzo y ven en tiempo real el trazo de la otra.

### 3.6. Cierre

El dibujo dura 60 segundos: una barra que rodea la obra se vacía mostrando el tiempo restante.

Al agotarse, se muestra la obra conjunta junto a la original y el Instagram del artista.

### 3.7. Resultado

Se imprime para cada participante un sticker de **11 × 7,5 cm** en adhesivo PVC, que sale por un extremo del módulo, y se muestra un código QR para la descarga digital.

### 3.8. Sistema de entrada (Input)

- Reconocimiento de los usuarios por medio de una cámara web ubicada sobre cada pantalla, la cual también capta la posición de las manos.
- El video llega mediante `getUserMedia` (WebRTC) a 30 cuadros por segundo, una cámara por ventana.
- La cámara no graba, solo se procesan los puntos de la mano.
- Un panel de control (tecla D) permite gestionar las obras, calibrar la pinza y ajustar el tamaño del sticker y la dirección del QR.

### 3.9. Procesamiento

El software, construido con MediaPipe en el computador, clasifica el gesto (mover, dibujar o terminar) y traduce la posición del dedo índice en trazos sobre el lienzo compartido.

Se usa MediaPipe Tasks Vision (GestureRecognizer en WebAssembly + GPU), que entrega 21 puntos de la mano (x, y, z) en metros y el gesto reconocido.

- La distancia 3D entre los puntos 4 y 8 define la pinza.
- La distancia entre 0 y 9 define la escala de la mano.
- La pinza se detecta con histéresis: dibuja bajo 2,8 cm y suelta sobre 3,8 cm.
- Se utiliza una calibración por mediana de 3 s con la mano cerrada y 3 s abierta.
- Un filtro One Euro y una confirmación de 2 cuadros quitan el temblor sin agregar retraso.
- El punto medio entre 4 y 8 se lleva al lienzo (Canvas 2D), donde la pinza cerrada dibuja una curva suave.

### 3.10. Sistema de salida (Output)

Unas 30 veces por segundo, cada lado guarda sus trazos nuevos en `localStorage` y el otro los lee, por lo que ambos monitores muestran el dibujo mientras se hace.

Al terminar:

- La impresora térmica Zebra ZD230 imprime el sticker automáticamente.
- El código QR lleva el dibujo dentro de la dirección y abre `sticker.html`, publicado en GitHub Pages.
- La página genera en el celular un PNG transparente que se guarda con la Web Share API.
- La Web Audio API da avisos sonoros de cuenta regresiva e impresión.

---

# 4. SOFTWARE

Aplicación web en HTML5 y JavaScript que corre de forma local en Google Chrome, sin servidor.

### Tecnologías utilizadas

| Tecnología | Función |
|:---|:---|
| **MediaPipe Tasks Vision (GestureRecognizer)** | Detección de manos y gestos. |
| **getUserMedia (WebRTC)** | Captura de las cámaras. |
| **Canvas 2D** | Lienzo de dibujo. |
| **localStorage** | Sincronización entre las dos pantallas. |
| **Web Share API** | Guardado del sticker digital. |
| **Web Audio API** | Sonidos. |
| **GitHub Pages** | Publicación de `sticker.html`. |

---

# 5. FUNDAMENTACIÓN

El Paseo Ahumada es una de las vías peatonales más transitadas de Santiago. Su uso se concentra en el desplazamiento: el peatón circula de forma rápida y continua, sin pausas ni interacción con otros, ya que el paseo no invita a la detención del transeúnte.

Al mismo tiempo, artistas emergentes difunden su obra en la ciudad mediante stickers.

Según *Stick To It*, episodio 1: «Sticky Community», se definen como un formato asequible, intercambiable y coleccionable que funciona como tarjeta de presentación.

Este tipo de intervención constituye una «práctica estética y política que tensiona los límites entre el arte, la comunicación y los espacios públicos de la ciudad», según Flores Guevara et al. (2026).

El tema es vigente: la Política Nacional de Artes de la Visualidad 2025–2030, en su objetivo de habitabilidad y gestión de espacios, promueve el espacio público como lugar para las artes visuales mediante exposiciones al aire libre y circuitos de arte urbano (Ministerio de las Culturas, las Artes y el Patrimonio, 2025).

Bajo esto, nuestro proyecto se enfoca en desarrollar y promover un arte callejero que está presente en las calles de Chile, donde se busca difundir y apoyar a nuestros artistas nacionales.

Lo hace mediante el mismo medio con el que ellos buscan ser reconocidos.

---

# 6. PERSONA USUARIA OBJETIVO

### Usuario principal

Transeúntes de distintos rangos etarios que circulan y disponen de pocos minutos.

Por eso la experiencia no requiere instrucciones escritas, conocimientos previos ni manipular objetos.

### Usuario secundario

Artistas nacionales emergentes que difunden su obra mediante stickers.

Participan a través de una convocatoria abierta y obtienen difusión a cambio.

---

# 7. CONTEXTO Y PROBLEMA

En octubre de 2026 se visitó el Paseo Ahumada un domingo a las 16:00.

La observación se centró en los cruces con Agustinas y con Huérfanos e incluyó un registro fotográfico y apuntes sobre el público, el movimiento, el comercio y la infraestructura.

Se observó lo siguiente:

- Público diverso en edad y propósito, con desplazamiento rápido y en una misma dirección.
- Escasa interacción entre transeúntes.
- Mobiliario que no invita a la pausa.
- Presencia de stickers de artistas callejeros en postes y señalética, que pasan inadvertidos para el peatón.

Además, se revisaron el origen del paseo y sus decisiones de diseño.

El paseo fue peatonalizado entre 1977 y 1978 con proyecto del arquitecto Álvaro Guridi, como respuesta a la pérdida de atractivo comercial del centro.

---

# 8. PROBLEMA Y OPORTUNIDAD

En el Paseo Ahumada el peatón transita de forma rápida y continua, sin detenerse ni interactuar con otras personas, porque el espacio y su mobiliario están diseñados para el paso y no para la permanencia.

Esto afecta a quienes recorren el centro de Santiago, que no encuentran instancias de pausa ni de encuentro.

La observación en terreno y la revisión del diseño del paseo lo confirman.

**La oportunidad consiste en detener brevemente al transeúnte y hacerlo parte de la obra.**

---

# 9. OBJETIVOS

1. Ofrecer al transeúnte una pausa breve que interrumpa su rutina.
2. Generar interacción y colaboración entre personas mediante una tarea compartida.
3. Difundir la obra de artistas nacionales y emergentes en el espacio público y en redes sociales.

---

# 10. OBJETIVOS DE DESARROLLO SOSTENIBLE (ODS)

### ODS 11: Ciudades y comunidades sostenibles

El proyecto contribuye a espacios públicos inclusivos y accesibles (meta 11.7), al convertir un lugar de paso en un punto de encuentro, y a la protección del patrimonio cultural (meta 11.4), al difundir el arte urbano nacional.

---

# 11. PROCESO

Al observar la presencia de stickers en el Paseo Ahumada, la primera idea fue una máquina que entregara uno como recompensa a partir de una acción del usuario.

Luego se estudió a fondo el origen y el contexto del sticker.

A partir del documental *Stick To It* se identificaron sus características: al producirse con un medio asequible, se vuelve masivo, y los artistas los intercambian entre sí como una forma de apoyarse dentro de su comunidad.

Esa lógica de colaboración llevó a la pregunta de cómo unir de la misma forma a los artistas nacionales, mediante una interacción entretenida que también difundiera su obra entre personas ajenas al circuito del sticker.

Para ello se investigó qué significa el sticker para distintas personas: algunas lo definen como un medio de expresión y otras como vandalismo.

Pese a esas posturas opuestas, se encontró que el Estado chileno promueve el arte en los espacios abiertos de la ciudad mediante la Política Nacional de Artes de la Visualidad 2025–2030.

Con ese respaldo, el proyecto tomó un enfoque más formal.

En paralelo, el tiempo que los transeúntes se detienen en el paseo definió la duración de la experiencia, y los referentes Small World Machines, Puppet Parade, Body Sketches y Pegados orientaron la idea hacia una dinámica en pareja en la que dos usuarios recrean juntos la obra de un artista nacional.

En las pruebas se trabajó el seguimiento de manos con MediaPipe, se eligieron gestos concretos para dibujar y el resultado cambió de una postal a un sticker con versión digital.

Finalmente, el prototipo se pensó como una estructura de gran escala para destacar en el espacio público.

---

# 12. RESULTADO

El resultado es una respuesta al estudio del Paseo Ahumada, un lugar concurrido que no invita a la detención del transeúnte.

Se trata de un módulo vertical de madera de **1.800 × 700 mm**, cubierto con tela negra y con una pantalla en cada cara.

El módulo ofrece una pausa breve en el recorrido: dos usuarios recrean juntos una obra mediante movimientos corporales, y quienes pasan se acercan atraídos por esos mismos movimientos.

Cada reinterpretación es única y sale del módulo en formato físico y digital, lo que extiende la difusión de los artistas nacionales.

Al ser trasladable, el módulo puede replicarse en otros espacios públicos.

---

# 13. CONCLUSIONES

El prototipo cumple con su propósito: detener brevemente al transeúnte, generar un encuentro entre dos personas y difundir la obra de artistas nacionales en formato físico y digital.

Como mejora, se propone elevar la calidad de los materiales para una versión pensada a escala de uso real por transeúntes y con una terminación más profesional, que resista el uso continuo en el espacio público.

---

# 14. SISTEMA

## 14.1. Esquema general

### Actores

- Dos participantes (A y B).
- Artistas emergentes.
- Transeúntes que observan.

### Componentes

- Dos cámaras web.
- Dos monitores.
- Notebook.
- Impresora.
- Estructura de pino cepillado.
- Tela negra de revestimiento.

### Relaciones

- Cada cámara capta las manos de un participante.
- El software procesa los gestos y actualiza el lienzo compartido en ambos monitores.
- Al terminar, la impresora entrega los stickers y la pantalla muestra el código QR.
- Los artistas aportan las obras mediante una postulación en línea.

## 14.2. Esquema electrónico

Todos los componentes son USB y HDMI conectados al computador:

- Las dos cámaras web se conectan por USB.
- La impresora Zebra ZD230 (203 dpi) se conecta por USB.
- Los dos monitores se conectan por HDMI.

---

# 15. BILL OF MATERIALS

Listado de componentes, modelos, cantidades, precios y enlaces de compra utilizados para la construcción del módulo.

| Componente | Valor o modelo | Cantidad | Precio unitario | Subtotal | Link de compra |
|:---|:---|:---:|---:|---:|:---|
| Monitor | LG 22U401A-B, 22" | 2 | $69.990 | $139.980 | [LG](https://www.lg.com/cl/monitores/todos-los-monitores/22u401a-b/) |
| Cámara web | Webcam Full HD 1080p USB con micrófono y trípode | 2 | $14.990 | $29.980 | [Builder Shop](https://buildershop.com/products/webcam-camara-web-fullhd-1080p-usb-microfono-tripode) |
| Impresora | Zebra ZD230, impresora de etiquetas térmica | 1 | $274.636 + IVA | $274.636 | [Diprotec](https://diprotec.cl/productos/impresoras-2/impresoras-desktop/impresora-etiquetas-zebra-zd220/) |
| Papel adhesivo | Adhesivo PVC para stickers de 11 × 7,5 cm | 1 | $8.990 | $8.990 | [Paris](https://www.paris.cl/etiquetas-termicas-autoadhesivas-envios-100-x-150-mm-500-uds-blanco-MKMJS423EB.html) |
| Tela | Tela negra | 7 m | — | $8.200 | — |
| Pino cepillado | Pino certificado seco cepillado 1x2", 3,2 m | 6 | $1.590 | $9.540 | [Sodimac](https://www.sodimac.cl/sodimac-cl/articulo/110327420/Pino-Certificado-Seco-Cepillado-1x2-3,2-m/110327424) |
| Madera terciada | Terciado eucaliptus rosado 3 mm, 1,44 × 2,20 m | 1 | $9.310 | $9.310 | [Imperial](https://www.imperial.cl/terciados/terciado-eucaliptus-rosado-3-mm-144x220mt/product/104758) |
| Tornillos | Tornillo volcanita rosca madera 6 × 1 5/8", caja de 500 | 1 | $4.200 | $4.200 | [Sodimac](https://www.sodimac.cl/sodimac-cl/articulo/157958810/caja-500-tornillos-volcanita-rosca-madera-crs-zing-6-x-1-58-pulgadas-marca-flovi/157958811) |
| **TOTAL** | | | | **$484.836** | |

---

# 16. REFERENTES Y BIBLIOGRAFÍA

1. Coca-Cola (2013). *Small World Machines*. India y Pakistán.
2. Design I/O (2011). *Puppet Parade*. Nueva York.
3. Lieberman, Z. (2022). *Body Sketches*.
4. Proyecto universitario (2026). *Pegados*. Santiago.
5. Ministerio de las Culturas, las Artes y el Patrimonio (2025). *Política Nacional de Artes de la Visualidad 2025–2030*. Santiago.
6. Flores Guevara, S., Aboites Anguiano, A. y Guerrero Escudero, R. (2026). Arte urbano: el sticker art como elemento de apropiación y activismo en el espacio público. *Cuadernos del Centro de Estudios en Diseño y Comunicación*, 319, 173–190.
7. Deforges, A. (director) (2017). *Stick To It: A Sticker Anthology*, episodio 1: «Sticky Community» [serie documental]. Jakprints y Wallplay.

---

**NI TAN IGUAL**

*Una experiencia interactiva que transforma el espacio público en un lugar de encuentro, colaboración y difusión del arte urbano nacional.*
