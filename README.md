Ni tan igual
Módulo interactivo para el espacio público en el que dos transeúntes redibujan de memoria a base del movimiento corporal, la obra de un artista nacional relacionado al arte callejero y reciben un sticker con el resultado y difundiendo a los artistas. 
Acerca del proyecto
Grupo: 02 
Curso: Taller 4: Problema y concepto, DIS09221_C07, 2026-2
Docentes: Carolina Pino y Felipe Roa
Ayudante: Santiago Gaete
Tema asignado: Máquina y futuro
Lugar asignado: Paseo Ahumada
Integrantes
Nombre	GitHub	Rol
Josefa Navas	usuario-github	Investigación y gráfica
Fernando Bazaes	usuario-github	Código y electrónica
Javiera Ortega	usuario-github	Prototipo
Maura García	usuario-github	Prototipo
Entregables
Video
Ficha tabloide
Código
Máquina y futuro 
El dibujo que realiza la pareja a partir de la obra original nunca resulta idéntico a esta, donde cada una necesita de la otra para comenzar el dibujo, generando así una comunidad. El concepto se expresa en tres decisiones:
Memoria. La obra se muestra durante cinco segundos y luego se achica en un costado de la pantalla, por lo que busca generar un juego.
Comunidad**.** Ambas personas dibujan sobre el mismo lienzo, de modo que el resultado no pertenece a ninguna por separado. Cada persona ve el puntero de la otra de forma que necesitan ponerse de acuerdo para completar la obra.
Output**.** El sticker presenta la obra conjunta junto a la original y el Instagram del artista, junto con un QR mostrado en pantalla que genera un sticker digital.
Bajo el concepto de «Máquina y futuro», el módulo funciona como una máquina que interrumpe el flujo continuo del paseo, como una forma de reinsertar lo que era antes el paseo como un espacio de comunidad bajo espacios recreativos. Con este proyecto buscamos reinsertar el espacio de recreación por medio de los nuevos intereses de la comunidad. 
Descripción
Ni tan igual es un módulo de 1,80 m de alto y 70 cm de ancho con dos pantallas enfrentadas, una en cada cara. Dos personas, una a cada lado, observan durante cinco segundos la obra de un artista nacional emergente y luego la reconstruyen de memoria sobre un lienzo compartido, controlado mediante gestos de las manos y sin contacto con el equipo. Al finalizar, cada participante recibe un sticker impreso que contiene la obra conjunta, la obra original y el Instagram del artista. Además, un código QR permite descargar una versión digital para compartirla en historias de Instagram.
La experiencia dura como máximo cinco minutos. Sus objetivos son ofrecer una pausa en el trayecto, generar un vínculo entre usuarios y difundir el trabajo de artistas que circulan su obra mediante stickers. 
Implementación
Atracción. El movimiento de manos de quienes juegan atrae la atención de otros transeúntes.
Inicio. Una persona se ubica en cada cara del módulo. La experiencia comienza cuando ambas pantallas detectan a un participante. Para referencia de distancia situamos unas huellas de pisadas para referenciar dónde se deben ubicar los participantes. 
Prueba de gestos. En la primera etapa se enseñan los controles: la mano abierta deja de dibujar, la pinza (pulgar e índice juntos) dibuja y el pulgar arriba confirma.
Memorización. La obra, seleccionada al azar, aparece en ambas pantallas durante cinco segundos y luego se reduce a un costado, junto a la guía de gestos.
Dibujo en conjunto. Ambas personas dibujan sobre el mismo lienzo y ven en tiempo real el trazo de la otra.
**Cierre. ** El dibujo dura 60 segundos: una barra que rodea la obra se vacía mostrando el tiempo restante. Al agotarse, se muestra la obra conjunta junto a la original y el Instagram del artista.
Resultado. Se imprime para cada participante un sticker de 11 × 7,5 cm en adhesivo PVC, que sale por un extremo del módulo, y se muestra un código QR para la descarga digital.
Input: Reconocimiento de los usuarios por medio de una cámara web ubicada sobre cada pantalla, la cual también capta la posición de las manos. El video llega mediante getUserMedia (WebRTC) a 30 cuadros por segundo, una cámara por ventana; la cámara no graba, solo se procesan los puntos de la mano. Un panel de control  permite gestionar las obras, calibrar la pinza y ajustar el tamaño del sticker y la dirección del QR.
Procesamiento: el software, construido con MediaPipe en el computador, clasifica el gesto (mover, dibujar o terminar) y traduce la posición del dedo índice en trazos sobre el lienzo compartido. Se usa MediaPipe Tasks Vision (GestureRecognizer en WebAssembly + GPU), que entrega 21 puntos de la mano (x, y, z) en metros y el gesto reconocido. La distancia 3D entre los puntos 4 y 8 define la pinza, y la distancia entre 0 y 9 define la escala de la mano. La pinza se detecta con histéresis: dibuja bajo 2,8 cm y suelta sobre 3,8 cm, con una calibración por mediana de 3 s con la mano cerrada y 3 s abierta. Un filtro One Euro y una confirmación de 2 cuadros quitan el temblor sin agregar retraso. El punto medio entre 4 y 8 se lleva al lienzo (Canvas 2D), donde la pinza cerrada dibuja una curva suave.
Output: unas 30 veces por segundo, cada lado guarda sus trazos nuevos en localStorage y el otro los lee, por lo que ambos monitores muestran el dibujo mientras se hace. Al terminar, la impresora térmica Zebra ZD230 imprime el sticker automáticamente. El código QR lleva el dibujo dentro de la dirección y abre sticker.html, publicado en GitHub Pages, que genera en el celular un PNG transparente que se guarda con la Web Share API. La Web Audio API da avisos sonoros de cuenta regresiva e impresión.
Software
Aplicación web en HTML5 y JavaScript que corre de forma local en Google Chrome, sin servidor.
MediaPipe Tasks Vision (GestureRecognizer): detección de manos y gestos.
getUserMedia (WebRTC): captura de las cámaras.
Canvas 2D: lienzo de dibujo.
localStorage: sincronización entre las dos pantallas.
Web Share API: guardado del sticker digital.
Web Audio API: sonidos.
GitHub Pages: publicación de sticker.html.
Fundamentación
El Paseo Ahumada es una de las vías peatonales más transitadas de Santiago. Su uso se concentra en el desplazamiento: el peatón circula de forma rápida y continua, sin pausas ni interacción con otros, ya que el paseo no invita a la detención del transeúnte. 
Al mismo tiempo, artistas emergentes difunden su obra en la ciudad mediante stickers, Según Stick To It, episodio 1: «Sticky Community» se definen como un formato asequible, intercambiable y coleccionable que funciona como tarjeta de presentación. Este tipo de intervención constituye una «práctica estética y política que tensiona los límites entre el arte, la comunicación y los espacios públicos de la ciudad», según Flores Guevara et al. (2026).
El tema es vigente: la Política Nacional de Artes de la Visualidad 2025–2030, en su objetivo de habitabilidad y gestión de espacios, promueve el espacio público como lugar para las artes visuales mediante exposiciones al aire libre y circuitos de arte urbano (Ministerio de las Culturas, las Artes y el Patrimonio, 2025).
Bajo esto, nuestro proyecto se enfoca en desarrollar y promover un arte callejero que está presente en las calles de Chile, donde se busca difundir y apoyar a nuestros artistas nacionales. Lo hace mediante el mismo medio con el que ellos buscan ser reconocidos.
Persona usuaria objetivo
Usuario principal: transeúntes de distintos rangos etarios que circulan y disponen de pocos minutos. Por eso la experiencia no requiere instrucciones escritas, conocimientos previos ni manipular objetos.
Usuario secundario: artistas nacionales emergentes que difunden su obra mediante stickers. Participan a través de una convocatoria abierta y obtienen difusión a cambio.
Contexto y problema
En octubre de 2026 se visitó el Paseo Ahumada un domingo a las 16:00. La observación se centró en los cruces con Agustinas y con Huérfanos e incluyó un registro fotográfico y apuntes sobre el público, el movimiento, el comercio y la infraestructura. Se observó lo siguiente:
Público diverso en edad y propósito, con desplazamiento rápido y en una misma dirección.
Escasa interacción entre transeúntes.
Mobiliario que no invita a la pausa.
Presencia de stickers de artistas callejeros en postes y señalética, que pasan inadvertidos para el peatón.
Además, se revisaron el origen del paseo y sus decisiones de diseño. El paseo fue peatonalizado entre 1977 y 1978 con proyecto del arquitecto Álvaro Guridi, como respuesta a la pérdida de atractivo comercial del centro.
Problema y oportunidad
En el Paseo Ahumada el peatón transita de forma rápida y continua, sin detenerse ni interactuar con otras personas, porque el espacio y su mobiliario están diseñados para el paso y no para la permanencia. Esto afecta a quienes recorren el centro de Santiago, que no encuentran instancias de pausa ni de encuentro. La observación en terreno y la revisión del diseño del paseo lo confirman. La oportunidad consiste en detener brevemente al transeúnte y hacerlo parte de la obra.
Objetivos
Ofrecer al transeúnte una pausa breve que interrumpa su rutina.
Generar interacción y colaboración entre personas mediante una tarea compartida.
Difundir la obra de artistas nacionales y emergentes en el espacio público y en redes sociales.
Objetivos de Desarrollo Sostenible
ODS 11: Ciudades y comunidades sostenibles. El proyecto contribuye a espacios públicos inclusivos y accesibles (meta 11.7), al convertir un lugar de paso en un punto de encuentro, y a la protección del patrimonio cultural (meta 11.4), al difundir el arte urbano nacional.
Proceso
Al observar la presencia de stickers en el Paseo Ahumada, la primera idea fue una máquina que entregara uno como recompensa a partir de una acción del usuario. Luego se estudió a fondo el origen y el contexto del sticker. A partir del documental Stick To It se identificaron sus características: al producirse con un medio asequible, se vuelve masivo, y los artistas los intercambian entre sí como una forma de apoyarse dentro de su comunidad.
Esa lógica de colaboración llevó a la pregunta de cómo unir de la misma forma a los artistas nacionales, mediante una interacción entretenida que también difundiera su obra entre personas ajenas al circuito del sticker. Para ello se investigo qué significa el sticker para distintas personas: algunas lo definen como un medio de expresión y otras como vandalismo.
Pese a esas posturas opuestas, se encontró que el Estado chileno promueve el arte en los espacios abiertos de la ciudad mediante la Política Nacional de Artes de la Visualidad 2025–2030. Con ese respaldo, el proyecto tomó un enfoque más formal.
En paralelo, el tiempo que los transeúntes se detienen en el paseo definió la duración de la experiencia, y los referentes Small World Machines, Puppet Parade, Body Sketches y Pegados orientaron la idea hacia una dinámica en pareja en la que dos usuarios recrean juntos la obra de un artista nacional. En las pruebas se trabajó el seguimiento de manos con MediaPipe, se eligieron gestos concretos para dibujar y el resultado cambió de una postal a un sticker con versión digital. Finalmente, el prototipo se pensó como una estructura de gran escala para destacar en el espacio público.
Resultado
El resultado es una respuesta al estudio del Paseo Ahumada, un lugar concurrido que no invita a la detención del transeúnte. Se trata de un módulo vertical de madera de 1.800 × 700 mm, cubierto con tela negra y con una pantalla en cada cara.
El módulo ofrece una pausa breve en el recorrido: dos usuarios recrean juntos una obra mediante movimientos corporales, y quienes pasan se acercan atraídos por esos mismos movimientos. Cada reinterpretación es única y sale del módulo en formato físico y digital, lo que extiende la difusión de los artistas nacionales. Al ser trasladable, el módulo puede replicarse en otros espacios públicos.
Conclusiones
El prototipo cumple con su propósito: detener brevemente al transeúnte, generar un encuentro entre dos personas y difundir la obra de artistas nacionales en formato físico y digital.
Como mejora, se propone elevar la calidad de los materiales para una versión pensada a escala de uso real por transeúntes y con una terminación más profesional, que resista el uso continuo en el espacio público.
Sistema
Esquema general
Actores: dos participantes (A y B), artistas emergentes y transeúntes que observan.
Componentes: dos cámaras web, dos monitores, notebook, impresora, estructura de pino cepillado y tela negra de revestimiento.
Relaciones:
Cada cámara capta las manos de un participante.
El software procesa los gestos y actualiza el lienzo compartido en ambos monitores.
Al terminar, la impresora entrega los stickers y la pantalla muestra el código QR.
Los artistas aportan las obras mediante una postulación en línea.
Esquema electrónico
Todos los componentes son USB y HDMI conectados al computador: las dos cámaras web y la impresora Zebra ZD230 (203 dpi) por USB, y los dos monitores por HDMI.
Bill of materials
Componente	Valor o modelo	Cantidad	Precio unitario	Subtotal	Link de compra
Monitor	LG 22U401A-B, 22"	2	$69.990	$139.980	https://www.lg.com/cl/monitores/todos-los-monitores/22u401a-b/
Cámara web	Webcam Full HD 1080p USB con micrófono y trípode	2	$14.990	$29.980	https://buildershop.com/products/webcam-camara-web-fullhd-1080p-usb-microfono-tripode
Impresora	Zebra ZD230, impresora de etiquetas térmica	1	$274.636 + IVA	$274.636	https://diprotec.cl/productos/impresoras-2/impresoras-desktop/impresora-etiquetas-zebra-zd220/
Papel adhesivo	Adhesivo PVC para stickers de 11 × 7,5 cm	1	$8.990	$8.990	https://www.paris.cl/etiquetas-termicas-autoadhesivas-envios-100-x-150-mm-500-uds-blanco-MKMJS423EB.html
Tela	Tela negra	7 m	—	$8.200	—
Pino cepillado	Pino certificado seco cepillado 1x2", 3,2 m	6	$1.590	$9.540	https://www.sodimac.cl/sodimac-cl/articulo/110327420/Pino-Certificado-Seco-Cepillado-1x2-3,2-m/110327424
Madera terciada	Terciado eucaliptus rosado 3 mm, 1,44 x 2,20 m	1	$9.310	$9.310	https://www.imperial.cl/terciados/terciado-eucaliptus-rosado-3mm-144x220mt/product/104758
Tornillos	Tornillo volcanita rosca madera 6 x 1 5/8", caja de 500	1	$4.200	$4.200	https://www.sodimac.cl/sodimac-cl/articulo/157958810/caja-500-tornillos-volcanita-rosca-madera-crs-zing-6-x-1-58-pulgadas-marca-flovi/157958811
Total				$484.836	
Referentes y bibliografía
Coca-Cola (2013). Small World Machines. India y Pakistán.
Design I/O (2011). Puppet Parade. Nueva York.
Lieberman, Z. (2022). Body Sketches.
Proyecto universitario (2026). Pegados. Santiago.
Ministerio de las Culturas, las Artes y el Patrimonio (2025). Política Nacional de Artes de la Visualidad 2025–2030. Santiago.
Flores Guevara, S., Aboites Anguiano, A. y Guerrero Escudero, R. (2026). Arte urbano: el sticker art como elemento de apropiación y activismo en el espacio público. Cuadernos del Centro de Estudios en Diseño y Comunicación, 319, 173–190.
Deforges, A. (director) (2017). Stick To It: A Sticker Anthology, episodio 1: «Sticky Community» [serie documental]. Jakprints y Wallplay.
