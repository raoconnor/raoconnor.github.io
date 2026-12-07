# De tokens a GPUs: cómo controlar los costes de la IA empresarial con Nutanix Agent Gateway


![import-model](https://raoconnor.github.io/docs/assets/images/nai-gw.png)

> Si alguien en tu organización está desarrollando con modelos de IA, ¿qué factores influyen en el coste y cómo se puede lograr que sea predecible?

## Cómo el uso de la IA genera realmente costes

**1. Todo empieza con los tokens.** Un token es un pequeño fragmento de texto, aproximadamente tres cuartas partes de una palabra. Con los servicios de IA basados en API, el consumo de tokens se traduce directamente en coste. Con un modelo privado puede que no haya una factura por token, pero esos tokens siguen consumiendo capacidad de GPU y tiempo de procesamiento.

**2. La elección del modelo es un gran multiplicador.** Un modelo de frontera de gran tamaño puede costar un orden de magnitud más por token que uno pequeño, o incluso más. Muchas tareas útiles en una empresa, como clasificar un ticket, resumir un log o extraer campos de un formulario, no necesitan el modelo más grande.

**3. Los agentes lo multiplican todo.** Un chatbot hace una llamada por pregunta. Un agente hace muchas: planifica, llama a una herramienta, lee el resultado, vuelve a razonar y llama a otra herramienta. En cada paso se reenvía un contexto cada vez mayor. Una sola petición de un usuario puede convertirse en 10, 20 o 50 llamadas al modelo. Un bucle de reintentos o una tarea mal acotada puede consumir tokens sin control en tareas en segundo plano.

**4. La importancia del harness.** Un modelo por sí solo recibe texto y devuelve texto. El **harness del agente** es el software que lo envuelve y lo convierte en un agente. Contiene las instrucciones, indica al modelo qué herramientas puede usar, ejecuta las llamadas a herramientas, le devuelve los resultados, decide qué parte del historial se mantiene en el contexto y decide cuándo parar.

En términos de coste, el harness es donde se toman muchas de las decisiones más importantes, y son decisiones de los desarrolladores:

- **Cuántos pasos** puede dar un agente antes de que tenga que detenerse
- **Cuánto contexto** se reenvía en cada llamada: el historial completo o un resumen recortado
- **El comportamiento de reintento** cuando falla una llamada a una herramienta
- **Qué modelo** gestiona cada paso: un modelo grande para todo o uno más pequeño para los pasos sencillos

Dos harnesses que usen el mismo modelo para la misma tarea pueden diferir en coste varias veces. Por eso los tokens por tarea, medidos en el gateway, son una métrica tan útil: reflejan el resultado de todas esas decisiones sobre el harness.

Así que el coste no queda fijado al comprar las GPUs o firmar un contrato de API. Se ve influido a diario por el desarrollador que elige el modelo, escribe el prompt y decide cómo itera el agente.


## Entrenamiento frente a inferencia: dos perfiles de coste muy distintos

Los costes de la IA se dividen en dos categorías, y se comportan de forma diferente.

**El entrenamiento** es el proceso de construir un modelo. Implica hacer pasar una enorme cantidad de datos por un gran clúster de GPUs durante semanas o meses. Es muy caro y, para la mayoría de las empresas, evitable.

Lo que hacen las empresas en la práctica:

- **Fine-tuning (ajuste fino):** adaptar un modelo existente con tus propios datos. Es una versión reducida del entrenamiento: un pico de uso de GPU significativo pero acotado, medido en horas o días, que se ejecuta de forma ocasional.
- **Inferencia:** usar el modelo: cada pregunta formulada, cada resumen generado y cada paso de un agente. Aquí es donde se va tu dinero, y es **un coste recurrente.**

| | Entrenamiento / fine-tuning | Inferencia |
|---|---|---|
| Cuándo | Por proyecto, ocasional | Continua, 24/7 |
| Perfil de coste | Pico de GPU grande y puntual | Pequeño por petición, potencialmente enorme a escala |
| Quién lo genera | Equipo de ciencia de datos | Cada desarrollador, aplicación y agente |
| Cómo controlarlo | Presupuesto del proyecto | Elección del modelo, cuotas, enrutamiento y dimensionamiento adecuado |

**La conclusión para entender el coste:** la inferencia es la partida de coste a largo plazo, y depende de decisiones repartidas entre muchos equipos. Para que el gasto sea predecible, hace falta visibilidad en el punto y en el momento de uso.

En entornos on-premises, el coste de inferencia se manifiesta principalmente como **consumo de capacidad de GPU**: cuántas GPUs necesita un modelo, con qué eficiencia se utilizan, cuánta concurrencia soportan y con qué frecuencia esa capacidad tan cara está ociosa.

## ¿Qué problema resuelve un Agent Gateway?

![import-model](https://raoconnor.github.io/docs/assets/images/nutanix-ai.png)

Hoy en día las organizaciones usan la IA de distintas formas, pero aquí nos centraremos en ejecutar un modelo privado on-premises, descargado del repositorio público de modelos abiertos de Hugging Face.

**Un Agent Gateway es un único punto de control entre tus agentes y aplicaciones, por un lado, y los modelos y herramientas que utilizan, por otro.** Todas las peticiones pasan por él. Nutanix Agent Gateway forma parte de Nutanix Enterprise AI y ofrece:

- **Un único endpoint para modelos públicos y privados**, de modo que las aplicaciones llaman al gateway en lugar de a cada proveedor directamente
- **Seguimiento de tokens por equipo, usuario o agente**, de modo que el consumo se asigna a un responsable
- **Cuotas de consumo y límites de tasa basados en tokens**, de modo que los presupuestos se aplican, no solo se reportan
- **Gobierno de servidores MCP**: políticas de acceso y filtrado a nivel de herramienta para decidir qué agentes pueden usar qué herramientas


## Llevar los datos al momento de la decisión

La mayoría de las herramientas de costes actúan **a posteriori**. Recibes un informe, detectas el sobrecoste e intentas averiguar quién es el responsable y qué ha pasado. Para entonces, el dinero ya se ha gastado y, en cierta medida, se ha perdido la oportunidad de influir en las decisiones de los desarrolladores.

Un gateway lleva los datos de coste **al momento de la decisión**:

- **Los desarrolladores** ven el consumo de tokens de su propio agente mientras lo construyen, no a final de mes. «Este agente usa 40K tokens por tarea. ¿Podría un modelo más pequeño encargarse del paso 3?» se convierte en una conversación técnica habitual.
- **Los equipos de plataforma** fijan cuotas y límites antes de que un agente descontrolado se convierta en un problema grave. Una alerta al 80 % del uso previsto da pie a una conversación, y un corte al 100 % mantiene el problema contenido.
- **Finanzas y dirección** obtienen showback por equipo, lo que crea una base para plantear la pregunta de verdad: ¿cuánto cuesta este agente por cada resultado útil?

El gateway no toma decisiones de coste por nadie. Se asegura de que quienes deciden tengan los datos cuando todavía pueden cambiar el resultado.

## Ejecutar modelos de IA privados sobre infraestructura Nutanix

Descargar un modelo privado y desplegarlo on-premises no conlleva una factura por token, pero sí se consumen GPUs y otros recursos, así como tiempo de los ingenieros, y hay que tener en cuenta un posible riesgo en la cadena de suministro.

Nutanix Enterprise AI permite conectarse directamente al repositorio de Hugging Face para importar modelos.

Hay **dos categorías** de modelos, y la diferencia importa tanto en coste como en riesgo.

![import-model](https://raoconnor.github.io/docs/assets/images/import-model1.png)


### Categoría 1: modelos validados por Nutanix

Estos modelos han sido probados y prevalidados por Nutanix para ejecutarse en la plataforma. Lo que aportan:

- **Menor riesgo en la cadena de suministro.** Un archivo de modelo es software. Los repositorios públicos pueden alojar pesos manipulados, archivos que ejecutan código al cargarse o modelos con licencias poco claras. Usar un modelo ya validado reduce aquello en lo que confías a ciegas.
- **Requisitos de GPU y recursos conocidos.** Antes de desplegar sabes cuántas GPUs necesita, de qué tipo y cuánta memoria. Puedes planificar la capacidad y el coste antes de gastar.
- **Despliegue predecible.** Se sabe que funciona, así que no estarás resolviendo incidencias a las 2 de la madrugada.

### Categoría 2: modelos no validados

También puedes descargar otros modelos de Hugging Face. Esa flexibilidad es real y valiosa: un modelo nuevo, un modelo especializado para tu sector o uno que tus científicos de datos necesitan probar.

Pero asumes el trabajo que, de otro modo, habría hecho Nutanix:

- **Sin prevalidación:** el modelo no se ha probado en la plataforma.
- **Sin requisitos de GPU ni de recursos publicados:** tienes que calcular el dimensionamiento por tu cuenta.
- **Mayor probabilidad de fallo:** si lo dimensionas mal, el despliegue falla o rinde mal.

### Por qué es una conversación sobre costes, no solo técnica

El tamaño de un modelo es uno de los principales factores que determinan cuánta memoria de GPU necesita. Una regla aproximada es **parámetros × bytes por parámetro**. Un modelo de 7.000 millones de parámetros con precisión estándar de 16 bits necesita unos 14 GB de memoria de GPU solo para sus pesos. Un modelo de 70.000 millones de parámetros necesita unos 140 GB solo para sus pesos, lo que puede requerir varias GPUs, además de memoria adicional para las cargas de inferencia, el contexto y la concurrencia.

Si te equivocas con un modelo no validado, los costes se acumulan rápidamente:

- **Infradimensionado:** el despliegue falla, un ingeniero pasa un día resolviendo el problema y el proyecto se retrasa.
- **Sobredimensionado:** se reservan GPUs caras para un modelo que necesitaba la mitad, y siguen reservadas indefinidamente.
- **Prueba y error:** cada intento fallido bloquea capacidad de GPU que otros equipos podrían haber usado.

Un modelo validado te da los requisitos de recursos *antes* de comprometer GPUs, de modo que la decisión se toma con datos y no a base de prueba y error.

## ¿Quién necesita un gateway?

Probablemente necesitas uno si se cumple alguna de estas condiciones:

- Más de un equipo está desarrollando con LLMs o agentes
- Usas tanto APIs públicas de IA como modelos privados
- Hay equipos descargando modelos abiertos de Hugging Face para ejecutarlos on-premises
- Los agentes se conectan, o pronto se conectarán, a herramientas y datos internos mediante MCP
- Alguien ya ha preguntado «¿Por qué es tan alta nuestra factura de IA?» y nadie ha sabido responder
- Tienes normas de seguridad o cumplimiento sobre dónde pueden ir los datos y quién puede acceder a ellos

Si tienes un único equipo con una sola prueba de concepto, probablemente puedas esperar. Pero planifícalo antes de que llegue el segundo o el tercer equipo. Añadir gobierno a posteriori siempre es más difícil.

## ¿Qué hace falta para ponerlo en marcha?

A grandes rasgos, adoptar el gateway implica:

1. **La plataforma:** Agent Gateway se incluye con Nutanix Enterprise AI (GA en la versión 2.7; la gestión de servidores MCP pasó a GA en la 2.8). Si ya usas Enterprise AI, tienes la base.
2. **Elegir los modelos:** empieza con modelos validados por Nutanix siempre que sea posible, para conocer de antemano el dimensionamiento de GPU. Usa modelos no validados de Hugging Face de forma deliberada, primero en un entorno sandbox.
3. **Registrar los modelos:** tus modelos privados servidos en Nutanix, además de cualquier proveedor externo. Las claves de API de los proveedores se guardan en el gateway, no en la configuración de cada aplicación.
4. **Definir los consumidores:** equipos, usuarios y agentes, cada uno con su propio acceso e identidad.
5. **Establecer políticas:** cuotas, límites de tasa y a qué servidores MCP y herramientas puede acceder cada consumidor.
6. **Redirigir las aplicaciones:** los desarrolladores envían las peticiones al endpoint del gateway en lugar de directamente a los proveedores.
7. **Revisar los datos:** el consumo por consumidor se convierte en tu informe de showback y en el punto de partida de tus conversaciones de FinOps.

La tecnología es la parte fácil. El verdadero trabajo está en acordar **quién es responsable de cada presupuesto** y **qué cuota es razonable**. Empieza observando el consumo sin aplicar límites, aprende los patrones y después fija los límites.

## En resumen

Los costes de los agentes de IA se forman a partir de muchas pequeñas decisiones que desarrolladores y equipos de plataforma toman cada día: qué modelo usar, de dónde procede, cuánta capacidad de GPU recibe y cómo itera el agente. No puedes gobernar lo que no ves, ni cambiar una decisión una vez tomada. Un Agent Gateway, junto con modelos validados con requisitos de recursos conocidos, sitúa los datos de consumo y coste allí donde se toman las decisiones. Para los equipos de infraestructura es una oportunidad de ser quienes facilitan la IA de forma segura y asequible, y no quienes tienen que dar explicaciones sobre la factura.


*Las opiniones expresadas son exclusivamente mías.*

Tags:  #NutanixStories #MCExperts #MCX #Nutanix #NutanixMCX #MulticloudExperts #MCX #FinOps #AI #Tokenomics #AgenticAI #PlatformEngineering
