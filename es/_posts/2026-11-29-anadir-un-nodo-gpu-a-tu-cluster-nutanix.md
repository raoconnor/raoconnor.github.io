# Añadir un nodo GPU a tu clúster Nutanix
29 nov 2026 · Russell OConnor

*Tiempo estimado de lectura: 11 minutos*



![import-model](https://raoconnor.github.io/docs/assets/images/gpu.png)

## Diseñar antes de decidir

Para los clientes con inversiones ya realizadas en virtualización y motivos de peso para evitar la dependencia de la nube pública, ejecutar IA on-premises puede ser un reto que merece la pena plantearse.

Este artículo está pensado para quienes se plantean cómo ejecutar IA on-premises, y parte de la base de que vas a añadir un nodo GPU a una plataforma de virtualización existente.

Aquí me centro en Nutanix, pero en cualquier caso necesitas un fabricante que ya haya hecho esto antes y que conteste al teléfono para darte el soporte y la orientación que probablemente vas a necesitar.


### Requisitos de servidores

Planifica cuatro servidores físicos: los tres nodos Nutanix habituales y un nodo GPU que se une al mismo clúster.

| Servidor | Cantidad | Función en este despliegue | Especificación típica para una prueba |
| --- | --- | --- | --- |
| Nodos CPU existentes | 3 (el clúster Nutanix más pequeño) | Ejecutan Prism Central, Nutanix Files y todas las VMs de Kubernetes que no necesitan GPU | Nodos AHV estándar, con capacidad libre suficiente para las VMs que se indican más abajo |
| Nodo GPU | 1 | Ejecuta una VM worker GPU, con la GPU asignada en passthrough | 1 × GPU; 2 × CPUs de 32 núcleos; 384–512 GB de RAM; 4–6 unidades NVMe; 2 × 25 GbE; hardware certificado por el fabricante para la GPU |

El nodo GPU ejecuta AOS y AHV como cualquier otro nodo, así que también aporta almacenamiento y su propia Controller VM al clúster.

### El software, capa a capa

Cada producto de Nutanix cumple una función. De la base de la pila hacia arriba:

| Capa | Qué es | Qué hace en este despliegue | Licencia |
| --- | --- | --- | --- |
| AHV | El hipervisor de Nutanix | Ejecuta todas las VMs y asigna la GPU directamente (passthrough) a la VM worker GPU | Incluido en NCI |
| AOS | El almacenamiento distribuido de Nutanix | Proporciona los discos virtuales de todas las VMs, incluidos los nodos de Kubernetes | NCI. El servicio de despliegue de NAI de Nutanix indica NCI Ultimate como licencia necesaria |
| Prism Central | La consola de gestión de uno o varios clústeres | Desde donde gestionas el clúster. NKP se comunica con él para crear y eliminar sus VMs | Incluido en NCI |
| Nutanix Files (parte de Nutanix Unified Storage) | Servicios de ficheros (NFS y SMB) | Almacena los modelos descargados en un recurso compartido NFS, que Kubernetes monta mediante un driver de almacenamiento (CSI) | NUS. NCI incluye 1 TiB de capacidad de Files/Objects sin coste |
| NKP (Nutanix Kubernetes Platform) | La distribución de Kubernetes de Nutanix | Construye un clúster de Kubernetes a partir de VMs en AHV, con balanceador de carga, ingress y un catálogo de complementos | NKP Pro o Ultimate, o el paquete NAI-NKP |
| NVIDIA GPU Operator | Software de NVIDIA que se ejecuta dentro de Kubernetes | Instala el driver de la GPU, permite que Kubernetes vea y planifique la GPU, y exporta métricas de GPU | Gratuito; se instala desde el catálogo de NKP |
| NAI (Nutanix Enterprise AI) | La plataforma de servicio de modelos de Nutanix | Descarga modelos de Hugging Face o NVIDIA NIM, los ejecuta como endpoints compatibles con OpenAI, emite claves de API y muestra métricas de uso y de GPU | NAI Pro, licenciado por vCPU o por GB de memoria de GPU |
| NVIDIA AI Enterprise (opcional) | La suite de software con licencia de NVIDIA | Necesaria para vGPU (compartir una tarjeta) y normalmente para NIM en producción. No es necesaria para passthrough simple con modelos de Hugging Face | Licencia de NVIDIA; consúltalo con NVIDIA o con tu distribuidor |

### La plataforma Kubernetes

NKP construye la plataforma Kubernetes a partir de máquinas virtuales. Todo, salvo el worker GPU, se ejecuta en nodos CPU. Los requisitos de dimensionamiento de NKP proceden de D2iQ, la empresa cuya plataforma se convirtió en NKP. Su documentación exigía al menos tres nodos de plano de control y al menos cuatro nodos worker, con 4 vCPU y 16 GB para los nodos de plano de control y 8 vCPU y 32 GB para los workers.

Consulta la guía actual de NKP antes de montarlo.

| VM | Número | vCPU cada una | RAM cada una | Se ejecuta en |
| --- | --- | --- | --- | --- |
| Plano de control de NKP | 3 | 4 | 16 GB | Nodos CPU |
| Workers de NKP (incluidos los servicios propios de NAI) | 4–7 | 8 | 32 GB | Nodos CPU |
| Worker GPU | 1 | 16 | 192 GB (2 × los 96 GB de la GPU) | Nodo GPU |
| Prism Central | 1 (una sola VM pequeña basta para una prueba) | Consulta la guía de dimensionamiento de Prism Central | Consulta la guía de dimensionamiento de Prism Central | Nodos CPU |
| VMs de servidor de ficheros de Nutanix Files | Según la guía de Files (tres por defecto) | Consulta la guía de Files | Consulta la guía de Files | Nodos CPU |

NAI necesita tres workers para sus propios servicios. Planifica hasta siete workers en total. No obstante, en un entorno de pruebas, un mismo clúster NKP puede encargarse de ambas tareas: gestionar Kubernetes y ejecutar NAI.

Estimación aproximada para las VMs de Kubernetes: unas 60–85 vCPU y 370–470 GB de RAM, más Prism Central y Files. Revisa el capacity runway de Prism Central si piensas usar nodos existentes.

## Empieza por una conversación, no por una ficha técnica

Antes de pedir precio de cualquier hardware, siéntate con el equipo de IA o de desarrollo y acordad qué tiene que demostrar la prueba. No necesitas dominar su jerga. Necesitas saber lo suficiente para hacer las preguntas adecuadas y detectar qué respuestas van a determinar la factura del hardware.

Para empezar bastan cinco preguntas:

1. **¿Qué va a hacer?** Por ejemplo, un asistente de chat sobre documentos de la empresa, resumir informes o ayudar a los desarrolladores a escribir código. ¿Solo van a ejecutar modelos, o también entrenarlos o hacer fine-tuning?
2. **¿Qué modelo, o de qué tamaño?** Normalmente responderán algo como «Llama 8B» o «un modelo de 70B».
3. **¿Cuántas personas lo usarán a la vez** durante la prueba?
4. **¿Qué datos va a usar,** y pueden salir esos datos del centro de datos?
5. **¿Cómo se define el éxito,** y para cuándo necesitan una respuesta?

Este artículo es una introducción para ayudarte a mantener esa conversación. El GPU 101 que viene a continuación explica los términos que vas a oír, como VRAM, precisión y NVLink.

No te recomiendo que vayas por libre: habla con tu equipo de cuenta de Nutanix y pídeles que involucren a las personas adecuadas para orientar y validar tus decisiones.

## Elegir la GPU: un GPU 101

Para la IA, lo más importante de una GPU es cuánta memoria tiene y a qué velocidad puede leerla. Esta sección explica los términos que verás en todas las fichas técnicas, para que puedas leer una y saber qué importa.

### Primero, «GPU» y «tarjeta»

Una **GPU** (unidad de procesamiento gráfico) es un procesador diseñado para hacer miles de cálculos sencillos al mismo tiempo. Los modelos de IA son, en el fondo, enormes matrices de números que se multiplican entre sí, así que este tipo de trabajo en paralelo les va mucho mejor que una CPU de servidor con unas pocas decenas de núcleos.

En un servidor de centro de datos, la GPU viene en forma de **tarjeta**: una placa física, más o menos del tamaño de un libro de tapa dura, que se conecta a una **ranura PCIe** de la placa base del servidor. Lleva el chip de la GPU, su propia memoria y su disipador. La mayoría de las tarjetas de centro de datos son de doble ancho, es decir, cada una ocupa el espacio de dos ranuras. Cuando en este artículo hablo de «dos tarjetas», me refiero a dos GPUs físicas en un mismo servidor. Un servidor típico de 2U admite de una a cuatro tarjetas; los servidores más grandes, ocho.

Los mayores sistemas de entrenamiento usan otro formato, llamado **SXM**. En ellos, las GPUs van soldadas a una placa compartida (la HGX de NVIDIA) en lugar de conectarse como tarjetas. Para un entorno de pruebas con Nutanix, piensa en tarjetas PCIe.

### Las cinco cosas que hay que comparar

#### 1. VRAM: cuánto puede albergar la GPU

La **VRAM (video RAM, o memoria de GPU)** es la memoria que está en la propia tarjeta, junto al chip de la GPU. Es independiente de la RAM normal del servidor. La cantidad de datos que puede albergar la GPU determina qué modelos caben.

Mientras un modelo se ejecuta, en la VRAM tienen que estar dos cosas:

- **Los pesos del modelo.** Un modelo es un gran conjunto de números aprendidos durante el entrenamiento, llamados **parámetros**. «Llama 3.1 8B» significa 8.000 millones de parámetros. Todos ellos deben cargarse en la VRAM.
- **La caché KV.** La memoria a corto plazo del modelo para cada conversación: el prompt, los documentos que le hayas pasado y la respuesta que lleva hasta el momento. Crece con cada palabra y con cada usuario adicional.

Piensa en la VRAM como el banco de trabajo, y en la RAM y los discos del servidor como el almacén. La GPU solo puede trabajar con lo que está en el banco. Si el modelo no cabe, o bien no se carga, o bien lo que no cabe se trae del almacén a través de la ranura. Eso es entre diez y cincuenta veces más lento y hace que la prueba no sirva para nada.

Hoy las tarjetas van de 24 GB (L4) a 141 GB (H200 NVL).

Nota sobre los **pesos del modelo**  
Los **pesos del modelo** representan los patrones aprendidos durante el entrenamiento. La GPU carga estos pesos en la VRAM y realiza **cálculos matriciales** que producen unas puntuaciones llamadas **logits**. Un **logit es un número o valor**, mientras que **softmax es una función matemática** que convierte esas puntuaciones en probabilidades.

#### 2. Ancho de banda de memoria: a qué velocidad lee lo que alberga

El **ancho de banda de memoria** es cuántos gigabytes por segundo puede leer la GPU de su propia VRAM. Si la VRAM es el tamaño del banco de trabajo, el ancho de banda es la rapidez con la que puedes coger cosas de él.

Importa por la forma en que los modelos escriben sus respuestas. Generan texto **token** a token (un token equivale aproximadamente a tres cuartas partes de una palabra). Para generar cada token, la GPU recorre todos los pesos del modelo. Por eso la velocidad de la memoria, medida en GB/s o TB/s, es lo que limita la rapidez con que aparecen las respuestas.

El tipo de memoria determina el ancho de banda:

- **GDDR** (GDDR6, GDDR7) es la misma familia de memoria que se usa en las tarjetas gráficas para videojuegos. Es más barata y ofrece aproximadamente 0,3–1,6 TB/s. La usan la L4, la L40S y la RTX PRO 6000.
- **HBM** (memoria de alto ancho de banda) va apilada justo al lado del chip de la GPU. Es cara y ofrece aproximadamente 3–5 TB/s. La usan la H100 y la H200.

Así que dos tarjetas con la misma VRAM pueden comportarse de forma muy distinta para los usuarios. Las tarjetas con HBM responden más rápido a cada usuario y aguantan mejor cuando hay muchos usuarios.

#### 3. Precisión: cuántos bytes ocupa cada número

La **precisión** es el número de bytes que se usan para almacenar cada parámetro. Menos bytes significa un modelo más pequeño, que se carga más rápido y necesita menos ancho de banda, a costa de algo de exactitud.

Reducir la precisión se llama **cuantización**.

| Formato | Bytes por parámetro | Tamaño de un modelo 8B | Tamaño de un modelo 70B | Impacto en la calidad |
| --- | --- | --- | --- | --- |
| FP16 / BF16 («16 bits») | 2 | 16 GB | 140 GB | La referencia habitual |
| FP8 / INT8 («8 bits») | 1 | 8 GB | 70 GB | Normalmente difícil de notar |
| FP4 / INT4 («4 bits») | 0,5 | 4 GB | 35 GB | Perceptible en algunas tareas; pruébalo |

Una comparación conocida es la compresión de fotos. Un JPEG bien comprimido se ve igual que el original a la mitad de tamaño; si lo comprimes demasiado, empiezas a ver el deterioro.

La pega para quien compra el hardware: una GPU solo aprovecha al máximo la velocidad de un formato si lo admite de forma nativa. Cada generación de NVIDIA ha añadido un formato más pequeño:

- **Ampere** (A100, A10): hasta 16 bits e INT8.
- **Ada Lovelace** (L4, L40S) y **Hopper** (H100, H200): añaden FP8.
- **Blackwell** (RTX PRO 6000, B200): añade FP4.

Es importante saber si el equipo de IA tiene previsto ejecutar modelos de 8 o de 4 bits, para comprar una generación que admita ese formato.

#### 4. Interconexión: cómo se comunican las GPUs con el servidor y entre sí

La **interconexión** es el enlace que usa una GPU para mover datos. Hay dos tipos que conviene conocer.

- **PCIe** es la ranura estándar en la que se conecta cualquier tarjeta. Une la GPU con la CPU, la RAM y la red del servidor. Una ranura PCIe Gen4 x16 mueve unos 32 GB/s en cada sentido; Gen5 lo duplica hasta unos 64 GB/s.
- **NVLink** es el enlace directo entre GPUs de NVIDIA. En las tarjetas PCIe se presenta como un pequeño **puente** que se acopla sobre dos o cuatro tarjetas. Funciona a cientos de GB/s, unas diez veces más rápido que PCIe.

Esto solo importa cuando un modelo es demasiado grande para una sola tarjeta. En ese caso, el software de inferencia reparte el modelo entre varias GPUs (lo que se llama **paralelismo tensorial**), y las GPUs intercambian resultados parciales muchas veces por cada token. Con NVLink es rápido. Con PCIe funciona, pero más despacio, y la diferencia aumenta cuantas más GPUs haya.

Para un entorno de pruebas que ejecute un modelo por GPU, NVLink no es necesario.

#### 5. Compartir una GPU entre VMs

En Nutanix AHV hay tres formas de asignar una GPU a máquinas virtuales:

- **Passthrough.** Una GPU completa se asigna a una VM, como si estuviera conectada directamente a ella. Es la opción más sencilla y ofrece el máximo rendimiento. Es la elección habitual para IA.
- **vGPU.** El software de NVIDIA divide la memoria de una GPU en porciones fijas y reparte su capacidad de cómputo entre varias VMs. Requiere una licencia de NVIDIA. Es adecuado para varios modelos pequeños o para combinar escritorios virtuales e IA. Nutanix admite el particionado vGPU de las L4, L40 y RTX PRO 6000 Blackwell Server Edition.
- **MIG (Multi-Instance GPU).** La GPU se divide por hardware en GPUs más pequeñas y totalmente aisladas, cada una con su propia memoria y capacidad de cómputo. La RTX PRO 6000 admite hasta cuatro instancias MIG. Resulta útil cuando varios equipos comparten una tarjeta y no deben interferir entre sí.

### Alimentación y refrigeración: por qué las GPUs vienen dentro de servidores certificados

Una GPU de centro de datos no es una pieza que puedas añadir por tu cuenta. Depende del servidor que la rodea para la alimentación y el flujo de aire, por lo que se vende y se soporta como parte de una configuración de servidor certificada (o «cualificada»).

Las tarjetas de centro de datos tienen **refrigeración pasiva**: no llevan ventiladores propios, y son los ventiladores del servidor los que empujan el aire a través del disipador de la tarjeta. Un fabricante de servidores solo certifica una GPU después de probar una combinación concreta:

- **Flujo de aire.** Número de ventiladores, velocidades y deflectores de aire que mantienen la tarjeta fría a plena carga. Sin aire suficiente, la GPU hace **throttling**: se ralentiza a sí misma para evitar daños, de modo que los resultados de tu prueba parecen peores de lo que el hardware puede rendir realmente.
- **Alimentación.** Fuentes de alimentación con capacidad suficiente para las CPUs más todas las GPUs a pleno consumo, con redundancia, y el cable de alimentación auxiliar adecuado para cada tarjeta.
- **Ranuras y cantidad.** Qué ranuras admiten una tarjeta de doble ancho y cuántas tarjetas soporta el chasis.
- **Firmware.** BIOS, BMC y perfiles de ventilación que reconozcan la tarjeta.

Comprar la configuración certificada garantiza que toda la pila esté soportada por el fabricante del servidor, Nutanix y NVIDIA.

### Revisa el rack, no solo el servidor

Cada vatio que consume un servidor se convierte en calor que la sala tiene que evacuar. Un nodo GPU puede consumir entre 1,2 y 2,5 kW, tanto como entre cuatro y ocho hosts de virtualización típicos. Muchos racks empresariales existentes se diseñaron para unos 5–10 kW en total.

Añadir nodos GPU a un rack que ya está casi lleno provoca dos problemas:

- **Alimentación.** Las unidades de distribución de energía (PDUs) y los circuitos del rack tienen un límite fijo. Con alimentaciones redundantes A y B, cada una debe poder soportar todo el rack si la otra falla, así que el presupuesto utilizable es la mitad de la suma de las PDUs. Un nodo GPU a plena carga puede hacer que el rack supere ese límite y salte un magnetotérmico, lo que tumba todo lo demás que hay en el rack.
- **Refrigeración.** La refrigeración se diseña por rack o por fila. El calor adicional de un rack eleva la temperatura del aire que aspiran los racks vecinos. Las GPUs hacen throttling y los hosts cercanos empiezan a lanzar alarmas de temperatura.

Hazle tres preguntas a tu equipo de instalaciones: ¿cuál es el presupuesto de potencia por alimentación de este rack?, ¿cuánto consume hoy el rack? y ¿cuánto calor puede evacuar la refrigeración en esta posición?

### Ejemplo de selección de GPU

| GPU | Generación | VRAM | Ancho de banda de memoria (aprox.) | Formato nativo más pequeño | Potencia máx. | NVLink | Mejor uso en un entorno de pruebas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NVIDIA L4 | Ada Lovelace | 24 GB GDDR6 | ~300 GB/s | FP8 | 72 W | No | Modelos pequeños (hasta ~8B en FP8), embeddings, rerankers, bajo consumo |
| NVIDIA L40S | Ada Lovelace | 48 GB GDDR6 | ~860 GB/s | FP8 | 350 W | No | Modelos de 7–14B en FP16; clase 30B en FP8; cargas mixtas de IA y gráficos |
| NVIDIA RTX PRO 6000 Blackwell Server Edition | Blackwell | 96 GB GDDR7 | ~1,6 TB/s | FP4 | 400–600 W (configurable) | No | La mejor relación precio por GB hoy; 70B en FP8 repartido en dos tarjetas; MIG hasta 4 particiones |
| NVIDIA H100 NVL | Hopper | 94 GB HBM3 | ~3,9 TB/s | FP8 | 350–400 W | Sí (puente) | Más usuarios simultáneos, fine-tuning, respuestas más rápidas por usuario |
| NVIDIA H200 NVL | Hopper | 141 GB HBM3e | ~4,8 TB/s | FP8 | hasta 600 W | Sí (puente) | 70B en FP16 repartido en dos tarjetas, documentos largos, muchos usuarios |

Antes de hacer el pedido, consulta siempre las release notes de NAI y la lista de GPUs cualificadas de tu fabricante de servidores, y habla con Nutanix.

**Una regla práctica para un primer clúster de pruebas:** compra menos GPUs con más memoria cada una. Dos tarjetas de 96 GB te dan más opciones que cuatro de 24 GB, porque que un modelo no quepa en una sola GPU es el principal motivo por el que se atascan los pilotos.

*Las opiniones expresadas son exclusivamente mías.*

Tags: #NutanixStories #MCExperts #MCX #Nutanix #NutanixMCX #MulticloudExperts #MCX #GPUs #AI

## Fuentes

- [Nutanix — Run your AI in the cloud, or don't](https://www.nutanix.com/tech-center/blog/run-your-ai-in-the-cloud-or-dont-thats-the-point)
- [Nutanix — Compatibilidad de GPUs en NAI 2.5](https://www.nutanix.com/blog/nutanix-turns-ai-ambition-into-enterprise-control-and-customer-delight)
- [Nutanix — Una plataforma para EUC e IA (vGPU)](https://www.nutanix.com/library/solution-briefs/nvidia-vdi-for-ai)
- [Nutanix — Orquestación de infraestructura de AI factory](https://nutanix.com/blog/ochestrating-and-securing-ai-factory-infrastructure-with-nutanix-agentic-ai)
- [ServeTheHome — Familia RTX PRO 6000 Blackwell](https://www.servethehome.com/nvidia-rtx-pro-6000-blackwell-family-for-workstations-and-servers/)
- [AMAX — RTX PRO 6000 Server Edition frente a L40S](https://www.amax.com/nvidia-rtx-pro-6000-blackwell-server-edition-vs-nvidia-l40s/)
- [Nutanix — Opciones de software y licenciamiento de Cloud Platform](https://www.nutanix.com/products/software-options)
- [Nutanix — Descripción del servicio de despliegue NAI GPT](https://www.nutanix.com/content/dam/nutanix/en/resources/service-descriptions/sd-nai-gpt-deployment.pdf)
- [D2iQ — Requisitos de recursos de DKP 2.7](https://docs.d2iq.com/dkp/2.7/resource-requirements)
- [D2iQ — Requisitos de recursos de DKP 2.6](https://docs.d2iq.com/dkp/2.6/resource-requirements)
