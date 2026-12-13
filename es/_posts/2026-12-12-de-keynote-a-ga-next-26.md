# De la keynote a la GA: siguiendo la hoja de ruta de Chicago a lo largo de 2026

5 dic 2026 · @Russell OConnor · *Borrador — lectura de aprox. 8 minutos*

![import-model](https://raoconnor.github.io/docs/assets/images/next-26.png) 

#### Nutanix .NEXT 2026 (7-9 de abril) en Chicago dejó muchos anuncios de integraciones y nuevos productos y, como en cualquier keynote de conferencia, muchos de ellos eran elementos de la hoja de ruta previstos para su disponibilidad general (GA) en la segunda mitad del año.

#### A pocas semanas de que termine 2026, es un buen momento para revisar qué se ha lanzado y qué han declarado Nutanix o sus partners como disponible de forma general.

## Lanzado y en GA

| Anuncio | Prometido en abril | Estado a 5 dic 2026 | Ref. |
| --- | --- | --- | --- |
| NUS 5.3, Data Lens 2.0, NCM 2.0, NC2 en AWS GovCloud, migración zero-copy de vVols a AHV, integración con MongoDB | GA en el lanzamiento | **GA** | [1] |
| Service Provider Central (SP Central) | GA en el S2 de 2026 | **GA** — agosto de 2026 | [5][6] |
| Nutanix Enterprise AI 2.8 con MCP Gateway en GA | Parte de la propuesta de IA agéntica | **GA** — 26 ago 2026 | [5][14] |
| NKP Metal (Kubernetes sobre bare metal) | GA en el S2 de 2026 | **GA** en NKP 2.19 — 22 oct 2026 | [7] |
| Dell PowerStore como almacenamiento externo | Acceso anticipado, GA prevista | **Disponible** con NCI 7.6 — 28 jul 2026 | [8] |
| GC2 en AWS European Sovereign Cloud | "Más adelante este año" | **GA** (región de Alemania) — 28 jul 2026 | [9] |
| NC2 en Google Cloud con bare metal C3 e Hyperdisk | S2 de 2026 | **Disponible** con NCI 7.6 — julio de 2026 | [10] |
| NetApp ONTAP como almacenamiento externo para AHV | Más adelante en 2026 | **Disponible** — 27 oct 2026 | [11][12] |
| Migración zero-copy con NetApp Shift Toolkit | Parte de la propuesta de NetApp | "Próximamente" | [11] |
| Aceleración RDMA de NUS para almacenamiento de objetos S3 | Más adelante en 2026 | Solo **acceso anticipado** (sept. 2026) | [13] |
| Portal de IA multitenant para neoclouds y medición por uso en NCM | GA en el S2 de 2026 | No se ha encontrado anuncio de GA | [3] |
| FlexPod con Nutanix (Cisco + NetApp) | Más adelante en 2026 | No se ha encontrado anuncio de GA | [4][15] |
| "Nutanix Agentic AI" como solución completa | Solución completa en el S2 de 2026 | Componentes principales en GA; no se ha encontrado una declaración única de GA | [1][5] |

En resumen: la mayor parte de la hoja de ruta de infraestructura y de libertad de elección de almacenamiento, así como la propuesta de Kubernetes, ya ha llegado.

## Qué se ha lanzado: elección de almacenamiento y nube híbrida

El tema que más importa a los clientes que salen de VMware: ¿pueden ejecutar AHV sin renunciar al almacenamiento que ya tienen?

**Dell PowerStore** llegó primero. Dell y Nutanix lo anunciaron el 28 de julio. Se suma a PowerFlex, que fue la primera cabina externa integrada con Nutanix Cloud Platform.

**Pure Storage** (ahora Everpure) ya estaba antes de Chicago. Nutanix con FlashArray alcanzó la GA en diciembre de 2025.


**NetApp ONTAP** pasó a estar disponible en octubre de 2026. Conecta clústeres de cómputo AHV a cabinas NetApp existentes mediante NFS.
- Hay que tener en cuenta que Fibre Channel no está soportado para almacenamiento externo, por lo que un sistema ONTAP que sirva a vSphere por FC necesitará una ruta NFS para AHV [12b].


Lo que *todavía no* ha llegado es la integración con NetApp Shift Toolkit para la conversión de VM zero-copy, con los datos in situ. En el anuncio de octubre seguía descrita como disponible "próximamente". Para muchos, esa es la función que convierte un proyecto de migración en un trabajo de fin de semana, así que conviene seguirla de cerca.

En el lado de la nube híbrida, ambos elementos se han lanzado. **GC2 en AWS European Sovereign Cloud** alcanzó la GA el 28 de julio, empezando por la región de Alemania. **NC2 en Google Cloud** incorporó nodos bare metal C3 sin discos locales que usan Hyperdisk como almacenamiento principal.

## Qué se ha lanzado: Kubernetes y las piezas de la IA

**NKP Metal** es el ejemplo más claro de un elemento de la hoja de ruta que llegó según lo prometido. Estaba en acceso anticipado en .NEXT y se lanzó en NKP 2.19, que Nutanix anunció como disponible de forma general el 22 de octubre. Esta versión pone Kubernetes sobre bare metal bajo el mismo plano de control declarativo que los clústeres virtualizados, utilizando Foundation Central para el descubrimiento y aprovisionamiento de nodos.

En el lado de la IA, **Nutanix Enterprise AI 2.8** alcanzó la GA el 26 de agosto, incluido un MCP Gateway disponible de forma general dentro de Nutanix Agent Gateway para controlar cómo se conectan los agentes a las herramientas y los datos.

**SP Central**, el plano de control multitenant dirigido sobre todo a proveedores de servicios que abandonan el programa VMware Cloud Service Provider, entró en GA a mediados de agosto. Llega a tiempo, y es un gran paso para los proveedores regionales que necesitan una plataforma IaaS multitenant creíble.

## Qué significa esto si estás planificando una salida de VMware

Para el arquitecto de infraestructura empresarial, 2026 cumplió la mayor parte de lo prometido.

1. **El almacenamiento externo es ahora una opción de diseño real, no una diapositiva.** PowerFlex, PowerStore, Everpure FlashArray y NetApp ONTAP están todos soportados con AHV. El argumento de "no podemos dejar vSphere por nuestro parque de almacenamiento" es mucho más débil que hace un año. Eso sí, revisa el protocolo: estas integraciones son NFS o NVMe/TCP, no Fibre Channel.
2. **Kubernetes sobre bare metal está en GA.** Si estabas esperando a que NKP soportara bare metal, NKP 2.19 es la versión que hay que probar.
3. **Las opciones de nube soberana en Europa son reales.** GC2 en AWS European Sovereign Cloud ofrece a las organizaciones europeas una landing zone soberana documentada para cargas de trabajo de Nutanix.

Una cosa más que seguir: Nutanix acaba de anunciar **Nutanix Element**, orientado a entornos pequeños de hasta cuatro nodos, tanto en formato HCI como solo cómputo con cabinas externas de Dell, Everpure, Lenovo y NetApp. Se espera disponibilidad global a principios de 2027. Merece su propia revisión en .NEXT 2027.

## Veredicto

Comparado con la keynote de abril, Nutanix ha cumplido a tiempo la mayoría de sus promesas de infraestructura y plataforma, con algo de retraso en NetApp, y todavía no en la capa de IA para neoclouds ni en RDMA. Es un historial mejor que el que consiguen la mayoría de los fabricantes entre la keynote y la GA.

*Todos los estados corresponden al 5 de diciembre de 2026 y se basan en anuncios públicos. Consulta las referencias y las notas de versión oficiales antes de basarte en cualquiera de ellos.*

## Referencias

1. Nota de prensa de Nutanix, "Nutanix Delivers Complete Platform for the Agentic AI Era", 7 abr 2026 — https://www.nutanix.com/press-releases/2026/nutanix-delivers-complete-platform-for-the-agentic-ai-era
2. heise, "Nutanix: AI Platform, Bare-Metal Kubernetes, and Neocloud Services", abr 2026 — https://heise.de/-11252968
   - 2b. heise, "Nutanix: Partnerships with NetApp and Cisco lower VMware migration hurdle", abr 2026 — https://www.heise.de/en/news/Nutanix-Partnerships-with-NetApp-and-Cisco-lower-VMware-migration-hurdle-11249671.html
3. Nota de prensa de Nutanix, "Nutanix to Extend Nutanix Agentic AI, Empowering Neoclouds to Deliver Higher Value AI Services", 7 abr 2026 — https://www.nutanix.com/press-releases/2026/nutanix-to-extend-nutanix-agentic-ai-empowering-neoclouds-to-deliver-higher-value-ai-services
4. Nota de prensa de Nutanix/NetApp, "Nutanix and NetApp Form Strategic Alliance with New Integration for a Modern Cloud Platform", 7 abr 2026 — https://www.netapp.com/newsroom/press-releases/news-rel-20260407-695711/
5. Nota de prensa de Nutanix, "Nutanix Gives Enterprises the Freedom to Run Production Agentic AI Their Way", 26 ago 2026 — https://www.nutanix.com/press-releases/2026/nutanix-gives-enterprises-the-freedom-to-run-production-agentic-ai-their-way
6. Blog de la comunidad de Nutanix, "SP Central Enters GA", 15 ago 2026 — https://next.nutanix.com/community-blog-154/sp-central-enters-ga-the-control-tower-service-providers-have-been-waiting-for-45754
7. Blog de Nutanix, "Production AI Meets Dual Native Choice with NKP 2.19", 22 oct 2026 — https://www.nutanix.com/blog/production-ai-meets-dual-native-choice-with-nkp (véase también la actualización de producto de NKP 2.19: https://next.nutanix.com/product-updates/nutanix-kubernetes-platform-nkp-2-19-45966)
8. Virtualization Review, "Nutanix NCI 7.6 Adds Dell PowerStore Support", 28 jul 2026 — https://virtualizationreview.com/articles/2026/07/28/nutanix-nci-7-6-adds-dell-powerstore-support.aspx (blog de Nutanix: https://www.nutanix.com/blog/dell-powerstore-and-nutanix-cloud-platform)
9. Blog de Nutanix, "Nutanix Government Cloud Clusters is Now Generally Available in the AWS European Sovereign Cloud", 28 jul 2026 — https://www.nutanix.com/blog/nutanix-government-cloud-clusters-is-available-in-aws-european-sovereign-cloud
10. Blog de Nutanix, "NC2 on Google Cloud: The First 6 Months", 28 jul 2026 — https://www.nutanix.com/blog/nc2-on-google-cloud-the-first-6-months
11. Blog de Nutanix, "Nutanix Cloud Platform with NetApp is Now Available", 27 oct 2026 — https://www.nutanix.com/blog/reclaiming-control-delivering-virtualization-freedom
12. Blog de NetApp, "Preserving choice and freedom for virtualization" (referencia de versión de NCI) — https://www.netapp.com/blog/simplify-virtualization-migration-modernization/
    - 12b. Raj Patel, "NetApp ONTAP as External Storage for Nutanix AHV: How It Works and What to Check" (comunidad, no oficial) — https://rajpatel.co/?p=1763
13. Nutanix Tech Center, "Accelerating Objects Storage Performance with NUS Elite and S3/RDMA (Early Access)", 16 sept 2026 — https://www.nutanix.com/tech-center/blog/accelerating-objects-storage-performance-with-nus-elite-and-s3-rdma
14. Blocks & Files, "Nutanix adds more rooms to its agentic AI building", 26 ago 2026 — https://www.blocksandfiles.com/hci/2026/08/26/nutanix-adds-more-rooms-to-its-agentic-ai-building/5292580
15. HCI Insights, "Cisco at Nutanix .NEXT 2026" — https://www.hci-insights.com/cisco-at-nutanix-next-2026/
16. CXOToday, "Virtualization Vendors Court Small IT Environments as VMware Alternatives Multiply", dic 2026 — https://cxotoday.com/hardware/virtualization-small-it-environments-nutanix-element/

Etiquetas: #NutanixStories #.Next #Nutanix #MCX #MCExperts #NutanixMCX #MulticloudExperts
