# Las estrategias de IA multimodelo reducen los costes de inferencia.

Últimamente le he estado planteando una pregunta a la dirección: *"La empresa me ha casado con Copilot, pero en mi tiempo libre prefiero estar con Claude. ¿Puedo legitimar esta segunda relación?"* Incluso me he ofrecido a que me descuenten el coste de la suscripción del sueldo. Como la mayoría, quiero usar el mejor modelo, y me frustro cuando un modelo menos capaz no consigue los resultados que necesito.

En la FinOps Foundation Tech Summit de diciembre, hubo una presentación que me llamó la atención. Laurent Gil, de Cast AI, explicó **"Por qué el precio por token puede llevar a engaño y cómo medir lo que realmente cuesta un resultado"**.

Contó que la mayoría de los desarrolladores prefieren los modelos de IA más caros, y lo comparó con *"usar un Ferrari para ir a hacer la compra"*. Nuestra preferencia personal por un modelo concreto suele hacer que echemos mano de la herramienta más cara, incluso cuando una más barata haría el trabajo igual de bien.

## Por qué hay que poner un gateway en medio

En publicaciones recientes he escrito sobre los modos de balanceo de carga y failover de Nutanix Agent Gateway. La idea es cambiar la relación entre el consumidor y el modelo de monógama a poliamorosa. Aunque tengamos preferencias subjetivas, en realidad se trata de herramientas, y deberíamos usar la herramienta adecuada para cada trabajo.

Si medimos el coste en tokens por resultado y podemos obtener el mismo resultado a un coste mucho menor, ese es el primer paso para sacar el máximo partido a nuestro gasto en IA.

![import-model](https://raoconnor.github.io/docs/assets/images/ai-gateway.png)

## Pero ¿cómo elegimos el modelo?

Laurent explicó que Cast AI tiene una herramienta llamada Kimchi, que se sitúa entre los desarrolladores que trabajan con asistencia de IA y los modelos. Su auto-router mantiene la calidad mientras traslada a los desarrolladores a modelos con un coste por token más bajo.

![import-model](https://raoconnor.github.io/docs/assets/images/ai-auto-router.png)

Lo que realmente me hizo prestar atención, sin embargo, fue lo rápido que puede cambiar el coste por resultado. Cuando Amazon Ergo pasó a estar disponible de forma general el 1 de diciembre de 2026, redujo el coste en tokens por resultado. Laurent explicó que el auto-router lo detectó y cambió a los desarrolladores a Ergo, lo que supuso un ahorro considerable.

A medida que se lanzan nuevos modelos y los proveedores revisan sus precios por token, si no puedes cambiar de modelo con rapidez, estarás dejando ahorros sobre la mesa.

En un entorno regulado, es comprensible que la reacción ante el enrutamiento automático sea de cautela. Aun así, la primera pieza del puzle es un gateway de agentes que pueda limitar qué modelos están disponibles y que permita a un administrador dirigir el trabajo hacia modelos más baratos que sigan haciendo bien su función.


Tags: #Tokenomics #FinOps #AI #NutanixStories #Nutanix #MCX #MCExperts #NutanixMCX #MulticloudExperts
