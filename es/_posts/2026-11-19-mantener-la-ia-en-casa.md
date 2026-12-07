# Mantener la IA en casa: soberanía del dato, latencia y control de precios con Nutanix Enterprise AI

*17 de noviembre de 2026 · 8 min de lectura*

![import-model](https://raoconnor.github.io/docs/assets/images/mapeu.png)

## Por qué importa ahora

Para algunas organizaciones, el principal motivo para ejecutar IA en infraestructura privada no es el coste. Es el control: sobre adónde van los datos, qué leyes les afectan, con qué rapidez responde el sistema y cuánto costará el año que viene.
En 2026, estos cuatro factores se movieron a la vez.

En este artículo analizo cada una de estas presiones y, después, cómo responde a ellas un clúster privado de GPUs con Nutanix Enterprise AI (NAI).

> **Advertencia:**
> Una PoC construida sobre el framework de agentes nativo, la base de conocimiento y los servicios de guardrails de un hiperescalador no siempre se puede trasladar tal cual a un entorno on-premises. Habría que evaluar esas dependencias y, cuando sea necesario, sustituirlas o rediseñarlas, lo que añade esfuerzo de desarrollo, integración y pruebas.

## RGPD: la cuestión de las transferencias nunca desaparece del todo

Cada prompt enviado a una API pública es una transferencia de datos. Si contiene datos personales, el RGPD se aplica a su destino, a quién puede acceder a ellos y a la base jurídica que lo ampara. Para los datos de salud, genéticos o biométricos (categorías especiales del artículo 9 del RGPD), el listón es aún más alto.

La protección jurídica de las transferencias de datos entre la UE y EE. UU. podría cambiar.

El Marco de Privacidad de Datos (Data Privacy Framework, DPF) se creó para ofrecer a las organizaciones estadounidenses mecanismos fiables para transferir datos personales a Estados Unidos desde la Unión Europea, el Reino Unido y Suiza, con un nivel de protección coherente con la legislación de la UE, el Reino Unido y Suiza.

Aunque el DPF sigue en vigor hoy y cuenta con el respaldo de la Comisión Europea, una posible sentencia futura del Tribunal de Justicia de la UE que anulara el marco actual eliminaría de un día para otro la principal base jurídica de la mayoría de las transferencias de datos personales entre la UE y EE. UU.

Hay una segunda cuestión, independiente de la anterior: la CLOUD Act estadounidense. Permite a las autoridades de EE. UU. obligar a un proveedor estadounidense a entregar datos, estén donde estén los servidores. Una región europea de un hiperescalador o proveedor de IA estadounidense no elimina esa exposición. Y el DPF tampoco la aborda.

**Qué implica esto para la IA:** la IA en la nube puede plantear cuestiones de transferencias internacionales y de jurisdicción cuando los datos personales se procesan fuera. La inferencia alojada en el EEE, sobre infraestructura bajo tu control, elimina la vía de transferencia externa asociada a la inferencia y simplifica la soberanía del dato y el cumplimiento del RGPD.

## El Reglamento de IA de la UE: aplazado, no eliminado

El Ómnibus Digital sobre IA ha aplazado la entrada en vigor de los controles para sistemas de alto riesgo, pero no ha cambiado lo que exigen esas normas.

| Fecha | Qué se aplica |
| --- | --- |
| Desde el 2 de febrero de 2025 | Prácticas de IA prohibidas |
| Desde el 2 de agosto de 2025 | Obligaciones para modelos de IA de uso general (para los proveedores de modelos) |
| 2 de diciembre de 2027 | IA de alto riesgo independiente (Anexo III: empleo, crédito, educación, infraestructuras críticas, biometría) |
| 2 de agosto de 2028 | IA de alto riesgo integrada en productos regulados (Anexo I: productos sanitarios, maquinaria) |

A las organizaciones que despliegan un sistema de alto riesgo, el Reglamento les exige cosas que los equipos de infraestructura reconocerán:

- **Trazabilidad:** conservar los logs que genera el sistema y saber qué versión del modelo produjo cada resultado.
- **Supervisión humana:** personas capaces de supervisar, interpretar y anular las decisiones del sistema.
- **Monitorización y notificación de incidentes:** vigilar el sistema en funcionamiento y notificar los incidentes graves.
- **Control de los datos de entrada:** asegurarse de que lo que se introduce en el sistema es pertinente para su finalidad.

Nada de esto obliga legalmente a alojar los sistemas on-premises. Pero cada obligación es más fácil de demostrar cuando controlas la versión del modelo, los logs y el recorrido de los datos. Con una API pública, el modelo que hay detrás de un endpoint puede cambiar sin que lo sepas, y tu registro de auditoría depende en parte del del proveedor.

El aplazamiento es margen de maniobra, no un alivio. Los equipos que construyan ahora su gobernanza no estarán haciendo cola para las evaluaciones de conformidad junto a todos los demás a finales de 2027.

> **Nota:**
> Los hiperescaladores seguirán desarrollando controles que permitan a los clientes europeos cumplir requisitos normativos cada vez más exigentes. Sin embargo, la posible exposición de los datos sigue siendo un riesgo de cumplimiento y de soberanía. En los entornos más sensibles, sigue habiendo algo especialmente potente en poder, literalmente, desconectar la red externa y aislar físicamente el entorno.

## Latencia: la consistencia importa más que la velocidad bruta

El argumento de la latencia a favor de la inferencia privada tiene que ver con la previsibilidad y la proximidad, no con superar el hardware de un hiperescalador.

- **Distancia a los datos.** Una aplicación de generación aumentada por recuperación (RAG) obtiene documentos de sistemas internos, los envía al modelo y espera. Cuando el modelo está junto a los datos, esos viajes de ida y vuelta no salen del centro de datos.
- **Sin colas compartidas.** Una API pública funciona sobre infraestructura compartida del proveedor, donde los límites de tasa, la carga del servicio y los incidentes del propio proveedor pueden introducir una latencia que escapa a tu control directo.
- **Sedes con conexiones débiles.** Laboratorios, fábricas, hospitales y oficinas pueden seguir ejecutando IA en local cuando la WAN va lenta o está caída.
- **Optimización bajo tu control.** Nutanix Enterprise AI (NAI) 2.6 incorporó el enrutamiento consciente de la caché KV (en tech preview), que envía cada petición a la GPU que ya tiene su contexto. Esto reduce el tiempo hasta el primer token en chats de varios turnos y en documentos largos.

> **Seamos sinceros con las contrapartidas.**
> Un modelo de frontera ejecutándose sobre la infraestructura de GPUs más reciente de un hiperescalador puede ofrecer un mayor rendimiento bruto en tokens que un despliegue on-premises modesto. La ventaja de la inferencia privada no es, por tanto, necesariamente la velocidad máxima, sino una latencia predecible, la proximidad a los datos y el control. También hay una contrapartida económica: las GPUs propias necesitan un nivel de utilización suficiente para justificar su coste. Si pasan gran parte del tiempo ociosas, las APIs en la nube con pago por uso pueden resultar bastante más rentables.

## Cambios de precio y de modelo que no controlas

Con una API cerrada, un único proveedor controla el precio, la disponibilidad y el comportamiento del modelo, y puede cambiar cualquiera de ellos según su propio calendario.

No es una hipótesis. Los grandes laboratorios de IA revisan sus modelos de precios a medida que evolucionan sus productos, y esos cambios no esperan a tu ciclo presupuestario. En abril de 2026, por ejemplo, Anthropic pasó su plan empresarial de Claude de un precio fijo a un precio basado en el uso; para los usuarios intensivos, un cambio así puede alterar la factura a mitad de trimestre. DeepSeek programó la retirada de dos de sus modelos de API para julio de 2026. El ciclo de vida de los modelos se mide en meses; el del hardware empresarial, en años.

El coste de cambiar no está en la llamada a la API. Está en todo lo que se ha ajustado al comportamiento de un modelo concreto:

- prompts e instrucciones de sistema
- conjuntos de evaluación y guardrails
- embeddings en tu base de datos vectorial
- definiciones de herramientas y funciones
- la validación por parte del negocio de cómo se comportan los resultados

Cuando se retira un modelo, todo eso hay que volver a validarlo, en el plazo que marque el proveedor.

La inferencia privada cambia las reglas del juego. Los archivos de los modelos open-weight son tuyos, así que una versión sigue funcionando hasta que *tú* decidas retirarla. Nutanix Enterprise AI (NAI) se licencia por capacidad de memoria de GPU (o de vCPU), no por tokens, por lo que un uso más intensivo no cambia el coste de la licencia. Y puedes probar un modelo nuevo en paralelo con el anterior antes de cambiar.

> **Nota:**
> Los precios de las APIs han tendido a bajar con el tiempo. La infraestructura privada te protege de las subidas, pero también puede impedir que te beneficies de las bajadas.

## Dónde encaja Nutanix Enterprise AI

![import-model](https://raoconnor.github.io/docs/assets/images/nutanix-ai.png)

NAI es una capa privada de modelo como servicio. Ejecuta modelos open-weight de NVIDIA y Hugging Face en tus propios clústeres de GPU (o CPU) y los expone como endpoints de API seguros, a los que los desarrolladores llaman prácticamente igual que a una API pública. Funciona sobre Nutanix Kubernetes Platform, ya sea en infraestructura Nutanix o en Kubernetes en la nube pública.

| Presión | Qué aporta NAI en un clúster privado |
| --- | --- |
| Transferencias según el RGPD y la CLOUD Act | Los prompts, los documentos recuperados y los resultados permanecen en infraestructura propia, en el país que elijas. |
| Trazabilidad según el Reglamento de IA | Monitorización de modelos y APIs, monitorización del uso de GPU, auditoría de eventos y control de acceso basado en roles, con logs que no salen de la organización. |
| Supervisión y control de versiones según el Reglamento de IA | Fijas las versiones de los modelos y decides cuándo cambian. |
| Latencia | La inferencia se sitúa junto a tus datos; el enrutamiento consciente de la caché KV y la decodificación especulativa de vLLM (2.6) mejoran los tiempos de respuesta. |
| Cambios de precio y de modelo del proveedor | Licenciamiento por memoria de GPU o vCPU, no por tokens; modelos open-weight que conservas todo el tiempo que necesites. |
| Control de costes | El AI Gateway (en tech preview) añade límites de tasa de tokens por usuario como salvaguarda financiera. |

El AI Gateway es importante porque no obliga a elegir entre todo o nada. Ofrece una única API delante tanto de los modelos privados como de los proveedores externos, con la misma autenticación y visibilidad. Las cargas de trabajo sensibles siguen siendo privadas; las demás pueden usar un modelo público a través de la misma puerta de entrada.

> **Advertencias:**
> En primer lugar, la soberanía depende de toda la pila, no de un solo producto: dónde está el hardware, quién lo opera y qué telemetría o acceso de soporte está habilitado. Revisa esa configuración en entornos estrictos. En segundo lugar, inferencia privada significa modelos open-weight. Para algunas tareas, los modelos cerrados de frontera siguen estando por delante.

## Casos de uso y sectores

El argumento a favor de la inferencia privada es más sólido allí donde coinciden datos sensibles, regulación y una demanda estable.

| Sector | Casos de uso de ejemplo | Factor principal |
| --- | --- | --- |
| Sanidad y diagnóstico | Resumir informes de laboratorio y clínicos, codificar documentación clínica, buscar en procedimientos internos | Los datos de salud son una categoría especial según el RGPD; la IA en productos sanitarios entra en el Anexo I (2028) |
| Farmacia y ciencias de la vida | Buscar en documentación de I+D y ensayos, redactar solicitudes regulatorias | Datos de pacientes y propiedad intelectual de gran valor |
| Servicios financieros | Apoyo al análisis de crédito y riesgo, revisión de contratos, procesamiento de documentación KYC | La evaluación de solvencia es de alto riesgo según el Anexo III; escrutinio de DORA sobre la concentración en terceros proveedores de TIC |
| Sector público | Resúmenes de expedientes, correspondencia con la ciudadanía, búsqueda en el conocimiento interno | Mandatos de soberanía y datos de la ciudadanía |
| Industria | Asistentes de mantenimiento en planta, búsqueda en documentación técnica | Sedes en el edge, conexiones WAN débiles, propiedad intelectual de los diseños |
| Servicios jurídicos y profesionales | Búsqueda en documentos protegidos por el secreto profesional, redacción a partir de precedentes | Confidencialidad del cliente |

Una buena prueba para cualquier caso de uso: ¿te sentirías cómodo explicando a un regulador, o a un cliente, exactamente adónde fueron sus prompts?

## Argumentos a favor de la IA híbrida: soberanía donde importa, nube donde tiene sentido

La inferencia privada tiene contrapartidas reales. Las GPUs exigen una inversión inicial importante, las cargas de IA nativas de la nube pueden necesitar desarrollo adicional para funcionar on-premises, las competencias necesarias en infraestructura e IA siguen siendo escasas, y un clúster de GPUs infrautilizado conlleva prácticamente los mismos costes de capital y de operación que uno a pleno rendimiento.

El modelo práctico es enrutar según los datos y la carga de trabajo:

1. **Datos sensibles o regulados** (personales, de salud, financieros, propiedad intelectual): modelos privados en tu propio clúster.
2. **Cargas de trabajo estables y de gran volumen:** mantenlas en la nube pública cuando ya exista un desarrollo nativo de la nube significativo; plantéate la opción privada cuando haya infraestructura de GPU disponible y una demanda predecible que justifique la capacidad dedicada.
3. **Tareas puntuales, experimentales o que requieren modelos de frontera, con datos no sensibles:** API pública, a través del mismo AI Gateway.

Es el mismo patrón que los equipos de infraestructura ya aplican a la capacidad reservada y bajo demanda en la nube. La diferencia es que el factor decisivo son primero los datos, y después el coste.


Las opiniones expresadas son exclusivamente mías.

Tags: #NutanixStories #MCExperts #MCX #Nutanix #NutanixMCX #MulticloudExperts #MCX #AI

## Fuentes

- [EU-US Data Privacy Framework: how stable is the new framework? (FAST LTA)](https://www.fast-lta.de/en/blog/eu-us-data-privacy-framework-wie-stabil-ist-der-neue-rahmen)
- [Is the EU-US Data Privacy Framework at risk? The FTC ruling explained (SecurePrivacy)](https://secureprivacy.ai/blog/is-the-eu-us-data-privacy-framework-at-risk-the-ftc-ruling-explained-2026)
- [European Court of Justice to review challenge to the DPF (WilmerHale)](https://www.wilmerhale.com/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework)
- [Transatlantic data truce under threat (CEPA)](https://cepa.org/article/transatlantic-data-truce-under-threat/)
- [EU AI Act Digital Omnibus: the new high-risk deadlines after Council approval (SecurePrivacy)](https://secureprivacy.ai/blog/eu-ai-act-digital-omnibus-the-new-high-risk-ai-deadlines-after-council-approval)
- [EU legislators agree to delay for high-risk AI rules (Hogan Lovells)](https://www.hoganlovells.com/en/publications/eu-legislators-agree-to-delay-for-highrisk-ai-rules)
- [Locked, stocked, and losing budget: AI vendor lock-in bites back (The Register)](https://www.theregister.com/2026/04/28/locked_stocked_and_losing_budget/)
- [Vendor lock-in and migration risk (TechJack Solutions)](https://techjacksolutions.com/ai-knowledge-hub/vendor-lock-in-and-migration-risk/)
- [Opciones de software de Nutanix Cloud Platform (licenciamiento de NAI)](https://www.nutanix.com/products/software-options)
