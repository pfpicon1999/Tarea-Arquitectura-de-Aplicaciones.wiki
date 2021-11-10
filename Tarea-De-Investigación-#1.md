
# Arquitectura de Aplicaciones
## Nombre : Pablo Picón
## Fecha: 10/11/2021

# ¿Qué es un estilo arquitectónico?

Un aspecto muy importante dentro de la arquitectura de software son los patrones como diseño de la arquitectura, esto lo complementa los estilos arquitectónicos. Los estilos favorecen a un tratamiento estructural, teoría, la investigación, que por otra parte los patrones van por el diseño, practica, proceso y código.

Un «estilo» de arquitectura es un conjunto de decisiones de diseño arquitectural que son aplicables en un contexto de desarrollo específico, restringen las decisiones de diseño de un sistema a ese contexto y plantean como objetivo ciertas cualidades para el sistema resultante.

* Establecen un vocabulario común, donde se dan nombres a los componentes y conectores así como a los elementos de datos.
* Establecen un conjunto de reglas de configuración, como la topología del sistema. 
* Definen una semántica para las reglas de composición de los elementos. 
* Posibilitan el análisis de los sistemas construidos sobre el estilo.

<a href="url"><img src="https://images.slideplayer.es/40/11164730/slides/slide_2.jpg" height="400" width="400" ></a>

#  Estilo basado en Servicios

Basado en servicios La arquitectura es un híbrido del estilo de arquitectura de microservicios y se considera uno de los estilos de arquitectura más pragmáticos, principalmente debido a su flexibilidad arquitectónica. Aunque la arquitectura basada en servicios es una arquitectura distribuida, no tiene el mismo nivel de complejidad y costo que otras arquitecturas distribuidas, como microservicios o arquitectura impulsada por eventos, lo que la convierte en una opción muy popular para muchas aplicaciones relacionadas con la empresa.

## Topología

La topología básica de la arquitectura basada en servicios sigue una estructura distribuida en capas macro que consta de una interfaz de usuario implementada por separado, servicios generales remotos implementados por separado y una base de datos monolítica.

Los servicios dentro de este estilo de arquitectura son típicamente "porciones de una
aplicación" (generalmente llamadas servicios de dominio) que son independientes y se despliegan por separado. Los servicios se implementan normalmente de la misma manera que lo haría cualquier aplicación monolítica (como un archivo EAR, un archivo WAR o un ensamblado) y, como tal, no requieren contenedorización (aunque podría implementar un servicio de dominio en un contenedor como Docker).


# Estilo orientado a Servicios

La arquitectura orientada a los servicios (SOA) se define como un tipo de diseño de software que logra reutilizar sus elementos gracias a las interfaces de servicios que se comunican mediante una red con un lenguaje común. Un servicio es una unidad autónoma de una o más funciones del software cuyo funcionalidad es realizar una tarea específica, como puede ser recuperar cierta información o ejecutar una operación. 

Se puede decir que el SOA trata de integrar los elementos del software que se implementan y se mantienen por separado, y permite que se comuniquen entre sí y trabajen en conjunto para formar aplicaciones de software en distintos sistemas.

Algunos beneficios de la Arquitectura Orientada a Servicios son:

* Aumento de la eficiencia en los procesos.
* Amortización de la inversión realizada en sistemas.
* Reducción de costes de mantenimiento.
* Facilita la adaptación al cambio, con la integración con sistemas heredados.
* Fomento de la innovación orientada al desarrollo de servicios, acordes con el dinamismo de mercado. Se modernizan los sistemas obsoletos por razones económicas, funcionales o técnicas.

<a href="url"><img src="https://yamilpo.files.wordpress.com/2016/08/soa.png" height="400" width="400" ></a>


# Microservicios

Los microservicios son un tipo de arquitectura que sirve para diseñar aplicaciones. Lo que distingue a la arquitectura de microservicios de los enfoques tradicionales y monolíticos es la forma en que desglosa una aplicación en sus funciones principales. Cada función se denomina servicio y se puede diseñar e implementar de forma independiente. Esto permite que funcionen separados (y también, fallen por separado) sin afectar a los demás.

Entonces, un microservicio es la función principal de una aplicación que se ejecuta de forma independiente de los demás servicios. Sin embargo, una arquitectura de microservicios no solo se refiere a las funciones principales de una aplicación que no están conectadas directamente; se trata de reestructurar los equipos de desarrollo y la comunicación entre los servicios para estar preparados para las fallas inevitables, la futura necesidad de expansión y una nueva integración de las funciones.

<a href="url"><img src="https://www.redhat.com/cms/managed-files/monolithic-vs-microservices.png" height="400" width="400" ></a>



