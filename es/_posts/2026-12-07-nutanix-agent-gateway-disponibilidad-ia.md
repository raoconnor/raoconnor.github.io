
# Cómo Nutanix Agent Gateway ayuda a mejorar la disponibilidad de las aplicaciones que dependen de la IA

*06 de diciembre de 2026 · 5 min de lectura*




![import-model](https://raoconnor.github.io/docs/assets/images/ai-gw.png)

Una aplicación que llama a una API pública de IA puede dejar de responder cuando esa API desaparece, aunque no haya fallado nada dentro de tu propio centro de datos. Nutanix Agent Gateway cierra esa brecha: sitúa un único endpoint delante de varios modelos y, cuando los proveedores públicos fallan, recurre a un modelo privado. Mi compañero Nutanix Multicloud Expert [Marco Fabbri](https://marcofabbri.com/) ha grabado una demo práctica y muy clara que muestra exactamente esto, y merece diez minutos de tu tiempo.

## La IA ya es una dependencia como cualquier otra

Cada vez más herramientas internas, asistentes y agentes dependen de un modelo de lenguaje de gran tamaño para hacer su trabajo. La mayoría empiezan llamando directamente a una API pública: un proveedor, una clave, una dirección fija en el código de la aplicación.

Eso funciona hasta que deja de funcionar. El proveedor te limita porque has alcanzado tu cuota. Alguien cambia una regla del firewall y se corta el acceso saliente a internet. El proveedor sufre una caída. En todos los casos la aplicación falla, y el ticket le llega al equipo de infraestructura.

Nunca diseñaríamos una base de datos o una capa de almacenamiento con un punto único de fallo así. Los endpoints de IA merecen el mismo planteamiento.

## Qué hace Agent Gateway

Nutanix Agent Gateway forma parte de [Nutanix Enterprise AI](https://www.nutanix.com/library/datasheets/nutanix-enterprise-ai) (NAI). Ofrece a los desarrolladores una única API que da acceso tanto a modelos de frontera públicos como a modelos privados autoalojados. Pasó a disponibilidad general en NAI 2.7, como evolución del anterior AI Gateway y sus Unified Endpoints.

En cuanto a disponibilidad, la idea clave es el endpoint unificado:

- **Una dirección y una clave para la aplicación.** La aplicación nunca guarda la clave de API de un proveedor.
- **Varios destinos detrás.** Proveedores públicos como Anthropic, Google Gemini, OpenAI, Azure o Bedrock, además de modelos que ejecutas tú mismo en NAI.
- **Una estrategia de enrutamiento.** Con *Fallback Order*, las peticiones van al primer destino. Si falla, pasan al segundo y luego al tercero.

La aplicación sigue llamando al mismo endpoint. El gateway decide quién responde.

## Qué muestra la demo de Marco

Marco crea un endpoint unificado con tres destinos en orden: Claude, después Gemini y, por último, un fallback privado basado en Qwen 2.5 (0.5B), que se ejecuta en CPU con vLLM a unos 5 tokens por segundo.

Después rompe cosas a propósito:

 Qué se rompió -> Quién respondió -> Qué vio la aplicación

- Límites en la cuota del proveedor
- Bloqueo del tráfico hacia la API de los proveedores externos de IA
- Recuperación automática una vez restablecido el tráfico hacia la API de los proveedores externos de IA


La aplicación no necesitó ningún cambio en ninguno de estos casos.

## El detalle importante: rechazos frente a límites

La parte de la demo que más me gustó es sutil. Agent Gateway trata de forma distinta dos tipos de «no».

- **Un proveedor rechaza la petición** (cuota superada, inaccesible, con fallos). El gateway pasa al siguiente destino.
- **Se alcanza el límite fijado por el propio operador.** Marco asigna a una aplicación su propia clave con un límite de tokens (80 tokens por minuto en la demo, una funcionalidad en tech preview). Cuando esa aplicación lo supera, el gateway devuelve un 429 y *no* pasa al siguiente destino. Las demás aplicaciones, con sus propias claves, siguen funcionando.

Esto es importante. Sin ello, el fallback se convertiría en una forma de saltarse los presupuestos que has fijado. Una aplicación podría agotar su asignación y simplemente desbordarse hacia el siguiente modelo. Con ello, la disponibilidad y el control de costes trabajan juntos en lugar de enfrentarse.

## Qué llevar a producción


1. **Pon un gateway entre las aplicaciones y los modelos.** Un endpoint y una clave por aplicación, y ninguna clave de proveedor dentro del código de la aplicación.
2. **Ordena el fallback de forma deliberada.** Primero los proveedores públicos, por calidad y coste, y después, quizá, un modelo privado en tu propia infraestructura como última línea de defensa.
3. **Dimensiona el fallback privado para la carga que debe soportar.** Si tiene que atender a usuarios reales durante una caída, necesita capacidad real, lo que normalmente implica GPUs.
4. **Ten en cuenta la latencia adicional.** Mientras los proveedores cloud no estén accesibles, cada petición espera primero a que fallen. Las aplicaciones con timeouts ajustados deben tenerlo en cuenta.
5. **Mantén los límites por aplicación.** Evitan que el fallback se convierta en un agujero en tu presupuesto.

Para quien ya trabaja con Nutanix, este es un primer paso práctico hacia la IA híbrida: conservar la comodidad de los modelos públicos y ser dueño del camino que sigue respondiendo cuando no están disponibles.

## Ve y lee la demo de Marco

Marco recorre toda la configuración en la consola: habilitar modelos, añadir proveedores cloud, crear el endpoint unificado, emitir claves y ejecutar en directo cada prueba de fallo. El vídeo dura unos 11 minutos y el artículo cubre cada paso en detalle.

**Lee el artículo y mira el vídeo:** [AI That Keeps Answering, de Marco Fabbri](https://marcofabbri.com/nai-gateway-fallback/)

Ya que estás, echa un vistazo a [marcofabbri.com](https://marcofabbri.com/). Marco escribe con regularidad sobre Nutanix Enterprise AI, NKP y el uso de Nutanix como plataforma.

## Fuentes

- [AI That Keeps Answering, Marco Fabbri](https://marcofabbri.com/nai-gateway-fallback/)
- [Ficha técnica de Nutanix Enterprise AI](https://www.nutanix.com/library/datasheets/nutanix-enterprise-ai)
- [Nutanix Enterprise AI 2.7 is now available, Nutanix Community](https://next.nutanix.com/nutanix-agentic-ai-180/nutanix-enterprise-ai-nai-2-7-is-now-available-45620)
- [Introducing Nutanix Agent Gateway, blog de Nutanix](https://www.nutanix.com/blog/introducing-nutanix-agent-gateway)

Tags: #NutanixStories #MCExperts #MCX #Nutanix #NutanixMCX #MulticloudExperts #MCX
