![Generalitat Valenciana - CEUO / IES Poeta Paco Mollá (Alicante)](https://raw.githubusercontent.com/juliogaray/recursos/main/img/Cabecera_CEUO_IESPPM_NOFSE_Transparente.svg)
# C.E. RECURSOS Y SERVICIOS EN LA NUBE
# ADMINISTRACIÓN DE REDES EN LA NUBE

---

# Interconexión de VPC

(v20261204)

En estos apuntes vamos a examinar las distintas posibilidades de interconexión de VPC, propias o ajenas, dentro de Amazon Web Services (AWS).

Cada VPC (*Virtual Private Cloud*) constituye una red virtual aislada, en la que podemos desplegar y gestionar recursos de AWS. Sin embargo, en muchas arquitecturas necesitamos que los recursos de diferentes VPC puedan comunicarse entre sí, ya sea porque pertenecen a distintas aplicaciones, departamentos, entornos de trabajo o incluso cuentas de AWS.

Para establecer estas comunicaciones disponemos fundamentalmente de dos servicios con filosofías y objetivos diferentes:

- **AWS VPC Peering**

  Este servicio permite establecer una conexión directa entre dos VPC, posibilitando la comunicación entre sus recursos mediante direcciones IP privadas, sin necesidad de utilizar Internet público.

  Es una buena opción para arquitecturas relativamente pequeñas o para conectar redes concretas que necesitan comunicarse directamente. Cada conexión de *VPC Peering* es independiente y únicamente permite la comunicación entre las dos VPC que participan en ella.

  Esto significa que, en una arquitectura con múltiples VPC que necesiten conectarse entre sí, el número de conexiones puede aumentar rápidamente, haciendo que su administración resulte progresivamente más compleja.

- **AWS Transit Gateway**

  AWS Transit Gateway, en cambio, es un servicio diseñado para facilitar la interconexión a gran escala.

  Funciona como un *hub* central, permitiendo que múltiples VPC, cuentas de AWS y redes externas compartan una infraestructura común de encaminamiento.

  Con Transit Gateway, en lugar de configurar conexiones de emparejamiento entre cada par de VPC, todas ellas se conectan al *hub*. Este se encarga de encaminar el tráfico entre las distintas redes de acuerdo con sus tablas de rutas.

  Esto simplifica la administración de arquitecturas complejas y permite establecer políticas de conectividad y segmentación entre las redes conectadas.

**¿Cuándo elegir un método o el otro?**

La elección depende fundamentalmente de estos factores:

- **Escalabilidad:** Transit Gateway es más adecuado para arquitecturas con numerosas VPC. VPC Peering resulta especialmente apropiado para conexiones directas y específicas.
- **Simplicidad de gestión:** Transit Gateway permite centralizar el encaminamiento y reducir la cantidad de conexiones que hay que administrar.
- **Control de la conectividad:** Transit Gateway ofrece mayores posibilidades de segmentación mediante sus propias tablas de rutas.
- **Conectividad híbrida:** Transit Gateway permite integrar VPC con redes externas mediante VPN y Direct Connect.
- **Coste:** Transit Gateway suele tener un coste superior, especialmente en arquitecturas pequeñas, debido a sus tarifas por conexiones y procesamiento de datos.

Estudiemos ambos servicios con más detalle.

---

## AWS VPC Peering ![Icono de VPC Peering Connection](../img/VPCPeeringConnection.svg)

**AWS VPC Peering** es un servicio que permite conectar dos *Virtual Private Clouds (VPC)* dentro de la infraestructura de Amazon Web Services, ya sea en la misma región o en regiones distintas.

Con este servicio, es posible que dos redes VPC se comuniquen de manera privada utilizando sus direcciones IP, sin necesidad de atravesar la red pública de Internet.

### Concepto básico y funcionamiento de VPC Peering

Cada VPC en AWS constituye una red aislada que permite desplegar y gestionar recursos de manera independiente.

El servicio **VPC Peering** permite que dos de estas redes establezcan una comunicación directa mediante una conexión de emparejamiento (*peering connection*).

Esta conexión permite que los recursos de ambas VPC se comuniquen entre sí utilizando sus direcciones IP privadas, siempre que se hayan configurado adecuadamente las rutas y los controles de seguridad necesarios.

Es importante señalar que las dos VPC siguen siendo redes independientes: cada una conserva sus propios rangos de direcciones IP, subredes, tablas de rutas y mecanismos de seguridad. No se convierten en una única red.

VPC Peering puede establecerse entre VPC pertenecientes a una misma cuenta de AWS o a cuentas diferentes. También es posible conectar VPC situadas en distintas regiones.

### Ejemplos de aplicación

VPC Peering es especialmente apropiado en escenarios como:

- **Entornos de producción y desarrollo:** donde se necesitan distintas VPC por motivos de aislamiento, pero determinados recursos deben poder comunicarse.
- **División de recursos:** en aplicaciones de múltiples capas, donde diferentes componentes (bases de datos, servicios, *frontend*) están desplegados en VPC independientes.
- **Organizaciones multicuenta:** que necesitan conectar redes de diferentes cuentas de AWS para permitir la colaboración y el intercambio de información.
- **Compartición de servicios:** cuando varias redes necesitan acceder a recursos concretos de otra VPC.

### Ventajas

- **Simplicidad:** permite conectar directamente dos redes sin necesidad de desplegar una infraestructura adicional de encaminamiento.
- **Coste reducido:** no existe una tarifa específica por crear o mantener una conexión de Peering. Sí pueden aplicarse cargos por transferencia de datos, dependiendo de las zonas de disponibilidad y regiones implicadas.
- **Comunicación privada:** el tráfico entre las VPC no necesita utilizar Internet pública.
- **Rendimiento:** la comunicación se realiza sobre la infraestructura de red de AWS, sin necesidad de atravesar una pasarela adicional.

### Limitaciones

VPC Peering presenta algunas limitaciones que debemos tener en cuenta:

- **Conexión entre dos VPC:** cada conexión establece una relación directa entre dos VPC. Una misma VPC puede participar en varias conexiones, pero cada una es independiente.
- **Ausencia de encaminamiento transitivo:** no se permite utilizar una VPC como intermediaria para comunicar otras dos VPC.
- **Rangos de direcciones IP:** los bloques CIDR de las dos VPC no pueden solaparse, ni en IPv4 ni en IPv6.
- **Escalabilidad:** cuando aumenta el número de VPC que necesitan comunicarse entre sí, también aumenta el número de conexiones y de rutas que debemos administrar.
- **Ausencia de conectividad indirecta:** una VPC no puede utilizar los mecanismos de salida a Internet, VPN o Direct Connect de otra VPC a través de una conexión de Peering.

### El problema del encaminamiento transitivo

Una de las limitaciones más importantes de VPC Peering es que no permite el encaminamiento transitivo.

Veamos un ejemplo.

Imaginemos que tenemos tres VPC:

- VPC A: `10.0.0.0/16`
- VPC B: `10.1.0.0/16`
- VPC C: `10.2.0.0/16`

Establecemos dos conexiones de Peering:

- Una entre A y B.
- Otra entre A y C.

Los recursos de A podrán comunicarse con los de B y C, pero los recursos de B no podrán comunicarse con los de C utilizando A como intermediaria.

Para permitir la comunicación entre B y C, necesitaremos establecer una tercera conexión directa.

Por tanto, si queremos que todas las VPC de una arquitectura puedan comunicarse entre sí, necesitaremos establecer una conexión de Peering entre cada pareja de redes.

El número de conexiones necesarias para conectar completamente un conjunto de VPC es:

<p align="center">
  N =
  <span style="display:inline-flex; flex-direction:column;
               vertical-align:middle; text-align:center;">
    <span style="border-bottom:1px solid; padding:0 8px;">
      n(n − 1)
    </span>
    <span>2</span>
  </span>
</p>

Donde *n* representa el número de VPC.

Por ejemplo:

| Número de VPC | Conexiones necesarias |
|---:|---:|
| 2 | 1 |
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |
| 10 | 45 |

Como podemos observar, el número de conexiones crece rápidamente a medida que aumenta el número de redes. Esta circunstancia puede complicar considerablemente la administración de arquitecturas grandes.

### Encaminamiento y seguridad

Para que una conexión de VPC Peering funcione correctamente no basta con establecerla.

Es necesario configurar las tablas de rutas de las dos VPC para que el tráfico destinado a la red remota se dirija a través de la conexión de Peering.

Además, debemos comprobar que los grupos de seguridad (*Security Groups*) y las listas de control de acceso de red (*Network ACL*) permiten el tráfico correspondiente.

La configuración debe contemplar también el tráfico de retorno: ambas redes necesitan disponer de las rutas adecuadas.

Por último, debemos distinguir entre comunicación privada y comunicación cifrada. Que el tráfico no atraviese Internet público no significa necesariamente que esté cifrado de extremo a extremo. AWS cifra el tráfico de VPC Peering entre regiones antes de que salga de sus instalaciones, pero las aplicaciones que necesiten garantías adicionales de confidencialidad deben utilizar mecanismos de cifrado propios, como TLS.


&nbsp;
---

&nbsp;

## AWS Transit Gateway ![Icono de AWS Transit Gateway](../img/TransitGateway.svg)

Como ya hemos dicho, **AWS Transit Gateway** es un servicio de red que facilita la interconexión de múltiples redes en una arquitectura centralizada.

En lugar de conectar cada pareja de redes mediante conexiones independientes, Transit Gateway permite configurar un único *hub* o pasarela que centraliza las conexiones y el encaminamiento de múltiples *Virtual Private Clouds* (VPC), conexiones VPN y otros servicios de AWS.

### Objetivo y funcionamiento principal

El servicio AWS Transit Gateway está diseñado para arquitecturas de red a gran escala, como aquellas con múltiples VPC, redes empresariales híbridas o implementaciones con múltiples cuentas de AWS.

En lugar de crear conexiones punto a punto entre cada pareja de redes, Transit Gateway centraliza el encaminamiento del tráfico a través de un único elemento.

Cada VPC o red que queremos conectar debe establecer una conexión lógica con Transit Gateway, denominada *attachment*.

Una vez establecidas estas conexiones, Transit Gateway puede encaminar el tráfico entre las distintas redes, siempre que las rutas y las políticas de conectividad lo permitan.

La arquitectura resultante se conoce como _hub-and-spoke_ (centro y radios): Transit Gateway representa el _hub_ central y las diferentes redes conectadas constituyen los _spokes_ (radios).

Esta organización simplifica tanto el diseño como la administración de redes complejas y permite incorporar nuevas redes sin necesidad de establecer conexiones directas con todas las redes existentes.

### _Attachments_ y tablas de rutas

Para comprender el funcionamiento de Transit Gateway debemos conocer dos conceptos fundamentales:

1. **Attachments**

Un *attachment* es una conexión lógica entre Transit Gateway y otra infraestructura de red.

Los tipos de conexiones más habituales son:

- **VPC Attachment:** conecta una VPC con Transit Gateway.
- **VPN Attachment:** conecta una red externa mediante una VPN.
- **Direct Connect Gateway Attachment:** permite integrar una conexión AWS Direct Connect mediante un Direct Connect Gateway.
(Veremos en otro tema tanto VPN como AWS Direct Connect)
- **Peering Attachment:** permite conectar dos instancias de Transit Gateway, incluso situadas en regiones diferentes.

También existen otros tipos de _attachment,_ como Transit Gateway Connect, destinados a integraciones de red más específicas.

2. **Transit Gateway Route Tables**

Transit Gateway dispone de sus propias tablas de rutas, independientes de las tablas de rutas de las VPC.

Estas tablas determinan cómo debe encaminarse el tráfico entre las diferentes redes conectadas.

Podemos crear varias tablas de rutas dentro de un mismo Transit Gateway para establecer distintos dominios de comunicación y segmentar la conectividad.

Por ejemplo, una organización podría disponer de una tabla de rutas para las redes de producción y otra para las redes de desarrollo, evitando que ambas se comuniquen directamente.

Dentro de este mecanismo encontramos dos conceptos adicionales:

- **_Association_ (asociación):** vincula un _attachment_ con una tabla de rutas de Transit Gateway. Cada _attachment_ puede estar asociado a una única tabla de rutas.
- **_Propagation_ (propagación):** permite incorporar automáticamente a una o varias tablas de rutas las rutas anunciadas por un _attachment._

La asociación determina qué tabla de rutas se utiliza para encaminar el tráfico que entra en Transit Gateway desde un _attachment._ La propagación, por su parte, determina en qué tablas se incorporan las rutas que anuncia ese _attachment._

También podemos introducir rutas estáticas manualmente.

Esta combinación permite diseñar arquitecturas de encaminamiento bastante flexibles y establecer diferentes niveles de conectividad entre las redes.

### Encaminamiento del tráfico

Para que dos VPC conectadas a Transit Gateway puedan comunicarse correctamente, es necesario configurar tanto las tablas de rutas de las propias VPC como las tablas de rutas de Transit Gateway.

El recorrido de un paquete entre dos VPC es, de forma simplificada, el siguiente:

1. La tabla de rutas de la subred de origen identifica que el destino pertenece a otra VPC y dirige el tráfico hacia Transit Gateway.
2. Transit Gateway consulta la tabla de rutas asociada al attachment de origen y determina cuál es el attachment que permite alcanzar la red de destino.
3. El tráfico se entrega a la VPC de destino.
4. La tabla de rutas de la subred de destino permite el acceso al recurso correspondiente.

La comunicación también necesita disponer de una ruta de retorno válida.

Por tanto, no debemos olvidar que Transit Gateway no sustituye las tablas de rutas de las VPC: ambos mecanismos trabajan conjuntamente.

Además, los grupos de seguridad y las ACL de red de las VPC siguen aplicando sus correspondientes controles de acceso.

### Ventajas clave de AWS Transit Gateway

1. **Centralización y escalabilidad:** Transit Gateway actúa como un *hub* central, permitiendo conectar numerosas redes en una arquitectura de estrella. La incorporación de nuevas VPC no obliga a establecer conexiones directas con todas las existentes.

2. **Administración simplificada:** la arquitectura de tipo [*hub-and-spoke*](https://es.wikipedia.org/wiki/Paradigma_de_distribuci%C3%B3n_Spoke-hub) reduce la complejidad de las conexiones y facilita la gestión del encaminamiento.

3. **Encaminamiento transitivo:** a diferencia de VPC Peering, Transit Gateway permite encaminar tráfico entre diferentes redes conectadas al mismo servicio, siempre que las tablas de rutas lo permitan.

4. **Segmentación de redes:** permite crear diferentes tablas de rutas para controlar qué redes pueden comunicarse entre sí. Esto facilita la separación de entornos de producción, desarrollo, servicios compartidos, etc.

5. **Conectividad híbrida:** permite integrar redes VPC con infraestructuras externas mediante VPN y AWS Direct Connect, facilitando la construcción de arquitecturas híbridas.

6. **Integración entre cuentas:** una organización puede compartir Transit Gateway con otras cuentas de AWS mediante AWS Resource Access Manager (RAM), permitiendo que dichas cuentas conecten sus propias VPC a una infraestructura centralizada.

### Casos de uso

- **Conectar múltiples VPC:** para grandes entornos con numerosas VPC o múltiples cuentas de AWS, Transit Gateway permite gestionar el tráfico entre ellas de manera centralizada.
- **Redes híbridas:** permite conectar VPC con redes *on-premises* mediante VPN o Direct Connect, proporcionando una solución para integrar infraestructuras locales y recursos en la nube.
- **Estructuras de múltiples cuentas:** las organizaciones que utilizan diferentes cuentas de AWS pueden centralizar sus redes mediante Transit Gateway, facilitando la administración y el intercambio de recursos.
- **Segmentación de entornos:** permite establecer diferentes dominios de comunicación para separar redes de producción, desarrollo, pruebas y servicios compartidos.
- **Inspección centralizada del tráfico:** puede utilizarse para dirigir el tráfico a través de dispositivos de seguridad, como firewalls, antes de permitir su acceso a determinadas redes.

### Seguridad y rendimiento

Transit Gateway permite centralizar el encaminamiento y aplicar políticas de conectividad mediante sus tablas de rutas.

Esto facilita el control de las comunicaciones entre redes y permite diseñar arquitecturas en las que determinados flujos de tráfico deban atravesar dispositivos de inspección y seguridad.

Sin embargo, debemos tener presente que Transit Gateway no proporciona automáticamente todas estas medidas de seguridad: su implementación requiere una configuración adecuada de las rutas, los grupos de seguridad, las ACL y, cuando corresponda, los dispositivos de inspección.

Del mismo modo, aunque la comunicación entre las VPC puede realizarse sin utilizar Internet pública, esto no implica que el tráfico esté necesariamente cifrado de extremo a extremo.

En cuanto al rendimiento, Transit Gateway proporciona una infraestructura de encaminamiento administrada y escalable, pero la velocidad y latencia efectivas dependerán de las características de las conexiones, el tráfico y la arquitectura desplegada.

### Costes

A diferencia de VPC Peering, Transit Gateway tiene una estructura de costes propia.

Entre los principales conceptos facturables encontramos:

- **_Attachments:_** se aplican cargos por hora por las conexiones establecidas con Transit Gateway, según el tipo de attachment.
- **_Procesamiento de datos:_** se aplican cargos en función del volumen de tráfico que atraviesa Transit Gateway.
- **_Transferencia de datos:_** pueden aplicarse también las tarifas habituales de transferencia de datos de AWS, dependiendo del origen, destino y recorrido del tráfico.

Por tanto, el coste depende del número y tipo de conexiones, del volumen de tráfico y de las regiones implicadas.

---

## Comparación entre VPC Peering y Transit Gateway

Podemos resumir las principales diferencias entre ambos servicios en la siguiente tabla:

| Característica | VPC Peering | Transit Gateway |
|---|---|---|
| Arquitectura | Punto a punto | _Hub-and-spoke_ |
| Número de redes por conexión | Dos VPC | Múltiples redes |
| Encaminamiento transitivo | No | Sí, según las rutas |
| Tablas de rutas propias del servicio | No | Sí |
| Segmentación centralizada | No | Sí |
| Conexión entre cuentas | Sí | Sí |
| Conexión entre regiones | Sí | Sí, mediante TGW Peering |
| Conexión con redes externas | No directamente | Sí, mediante VPN y Direct Connect |
| Escalabilidad | Limitada por el número de conexiones | Alta |
| Coste específico por conexión | No | Sí |

### ¿Cuándo elegir un método o el otro?

**VPC Peering** es una buena elección cuando:

- Necesitamos conectar únicamente dos VPC.
- Las conexiones son relativamente pocas y específicas.
- Queremos una solución sencilla y de bajo coste.
- No necesitamos encaminamiento transitivo ni conectividad híbrida centralizada.

**Transit Gateway** es una buena elección cuando:

- Necesitamos conectar numerosas VPC.
- Queremos centralizar la administración del encaminamiento.
- Necesitamos comunicar diferentes redes a través de un elemento común.
- Queremos segmentar la conectividad mediante distintas tablas de rutas.
- Necesitamos integrar redes locales mediante VPN o Direct Connect.
- Nuestra arquitectura utiliza múltiples cuentas o regiones de AWS.

En definitiva, ambos servicios permiten establecer comunicaciones privadas entre redes, pero responden a necesidades diferentes.

VPC Peering proporciona una conexión directa entre dos redes independientes, mientras que Transit Gateway proporciona una infraestructura centralizada de encaminamiento que permite conectar y gestionar múltiples redes.

---

## Documentación oficial

Para ampliar los conocimientos sobre estos servicios y consultar sus características y limitaciones, podemos recurrir a la documentación oficial de AWS:

- [Amazon VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/).
- [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html).
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/).
- [Transit Gateway Route Tables](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html).
- [AWS Transit Gateway Pricing](https://aws.amazon.com/transit-gateway/pricing/).

&nbsp;

&nbsp;

&nbsp;

## Colofón
 
[![CC-BY-NC-SA](https://upload.wikimedia.org/wikipedia/commons/5/55/Cc_by-nc-sa_euro_icon.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es) 2026 [J. Garay](mailto:juliogaray.informatica@iespacomolla.es), [IES Poeta Paco Mollà](https://iespacomolla.es/), Alicante (España)
