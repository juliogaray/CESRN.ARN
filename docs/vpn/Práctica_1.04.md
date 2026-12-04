![Generalitat Valenciana - CEUO / IES Poeta Paco Mollá (Alicante)](https://raw.githubusercontent.com/juliogaray/recursos/main/img/Cabecera_CEUO_IESPPM_NOFSE_Transparente.svg)


# Configuración de una conexión entre VPCs de distintos alumnos

## Objetivos

Configurar una conexión de *VPC Peering* entre dos instancias EC2 alojadas en diferentes VPC (pertenecientes a cuentas de AWS distintas).

Aprenderemos:

- Aspectos importantes de la configuración de redes en AWS.
- Gestión de permisos y mecanismos de seguridad.
- Configuración de conexiones entre VPC de distintas cuentas.
- Encaminamiento entre redes privadas.
- Comprobación y diagnóstico de la conectividad entre redes.

Esta práctica debe ayudarte a comprender la configuración de interconexión de redes en AWS, el encaminamiento entre redes privadas y la importancia de la seguridad en entornos de nube.

> **NOTA:** Como es obvio, esta práctica se debe realizar por parejas. Cada alumno trabajará desde su propia cuenta de AWS.

### Entrega

Deberás:

- Documentar el proceso seguido, **incluyendo capturas de pantalla** de las operaciones más importantes.
- Verificar y explicar los resultados de vuestras pruebas de conectividad.
- Responder a estas preguntas:
  - ¿Cuál es la función del *VPC Peering* y en qué situaciones se utiliza?
  - ¿Por qué es importante configurar correctamente las tablas de enrutamiento?
  - ¿Qué limitaciones presenta VPC Peering respecto al encaminamiento entre redes?
  - ¿Qué otros métodos existen para conectar VPC de distintas cuentas?
  - ¿Qué diferencias existen entre una conexión privada y una conexión cifrada?

**Cada alumno/a debe entregar su propio trabajo**, independientemente del de su compañero/a de práctica.

Elabora y entrega un único archivo PDF con todo lo especificado, incluidas las preguntas y sus respuestas correspondientes.

No olvides indicar en tu documento los datos de cada elemento: nombre (asignado por ti), ID de AWS del elemento y características (rango de direcciones IP, conexiones, etc.).

Indica también los datos necesarios de tu compañero/a de práctica, incluyendo su nombre, su ID de cuenta de AWS y el identificador de su VPC.

---

## Paso 1: Configuración de las VPC

> **Atención:** puedes utilizar los recursos creados en prácticas anteriores. De los pasos que se detallan en este punto, ejecuta solamente los que sean necesarios.

> **NOTA sobre los rangos IP:** las VPC que vamos a conectar no pueden utilizar rangos de direcciones IP que se solapen. En principio, si has seguido correctamente las instrucciones de las prácticas anteriores, esto no debería ser un problema, ya que hemos utilizado el número de PC de clase como parte del rango IP.
>
> En los ejemplos siguientes se utilizan los rangos `10.41.0.0/16` y `10.71.0.0/16`, y subredes de ambos. Sustituye los números correspondientes por los que tengas asignados en clase, asegurándote de que los rangos de los dos alumnos sean diferentes y no se solapen.

Completa los siguientes pasos en tu propia cuenta:

### 1. Crear una VPC

- Ve a **VPC Dashboard > Your VPCs > Create VPC**.
- Asigna un nombre propio a la VPC, preferiblemente utilizando tus iniciales (por ejemplo, `vpc_jgg`).
- Selecciona un rango de direcciones IP único (por ejemplo, `10.41.0.0/16` para el estudiante 1 y `10.71.0.0/16` para el estudiante 2).
- Anota el identificador de la VPC y su rango CIDR.

### 2. Crear una subred

Crea una subred dentro de cada VPC:

- Asigna un nombre identificativo.
- Selecciona una zona de disponibilidad.
- Asigna una subred CIDR que esté dentro del rango de la VPC (por ejemplo, `10.41.1.0/24` y `10.71.1.0/24`).

Puedes utilizar una subred pública, como en las prácticas anteriores, para facilitar el acceso administrativo a las instancias EC2.

**Importante:** que una subred sea pública no es un requisito para establecer una conexión VPC Peering. La comunicación entre las dos VPC se realizará utilizando las direcciones IP privadas de las instancias, sin necesidad de utilizar Internet.

Si necesitas acceder a las instancias desde tu ordenador mediante SSH, la subred deberá disponer de la configuración necesaria para permitir dicho acceso (por ejemplo, una ruta hacia un Internet Gateway y una dirección IP pública).

### 3. Crear una instancia EC2

Lanza una instancia EC2 en la subred recién creada:

- Utiliza una imagen de **Amazon Linux**.
- Selecciona un tipo de instancia adecuado para las características de la práctica.
- Asigna un nombre identificativo.
- Configura un grupo de seguridad que permita el acceso administrativo necesario.

Puedes utilizar SSH o AWS Systems Manager Session Manager para administrar la instancia. Si utilizas SSM, necesitarás el perfil IAM y la conectividad con los servicios de Systems Manager correspondientes.

> **Nota:** cada estudiante debe anotar la **dirección IP privada** de su instancia EC2. Esta será la dirección que utilizaréis para comprobar la comunicación entre las dos VPC.

---

## Paso 2: Configurar la conexión de VPC Peering

Para establecer la conexión necesitaremos conocer algunos datos de la cuenta y de la VPC de nuestro compañero/a.

### 1. Obtener los datos del otro alumno

Intercambiad los siguientes datos:

- Nombre del alumno/a.
- **AWS Account ID:** identificador de su cuenta de AWS.
- **VPC ID:** identificador de la VPC que queremos conectar.
- Región de AWS en la que se encuentra dicha VPC.

Estos datos son suficientes para solicitar la conexión. No es necesario compartir contraseñas, claves privadas ni credenciales de acceso a AWS.

### 2. Crear la conexión de VPC Peering

Uno de los estudiantes iniciará la solicitud de conexión:

- Accede al **VPC Dashboard > Peering Connections**.
- Selecciona **Create Peering Connection**.
- Asigna un nombre identificativo a la conexión.
- Selecciona tu propia VPC como VPC solicitante (*Requester*).
- En la sección correspondiente a la VPC aceptante (*Accepter*), selecciona:
  - **Another account**, indicando el Account ID del otro estudiante.
  - La región en la que se encuentra su VPC.
  - El identificador de la VPC del otro estudiante.

Finalmente, solicita la conexión.

### 3. Aceptar la conexión de VPC Peering

El segundo estudiante debe acceder a su propia cuenta de AWS:

- Ir a **VPC Dashboard > Peering Connections**.
- Localizar la solicitud pendiente.
- Comprobar que corresponde a la VPC y a la cuenta del compañero.
- Aceptar la conexión (*Accept Request*).

Una vez aceptada, la conexión deberá aparecer con estado **Active**.

> **Importante:** una conexión de Peering en estado Active no significa que las redes ya puedan comunicarse. Todavía debemos configurar las tablas de rutas y los permisos de seguridad.

Anotad el identificador de la conexión de Peering (`pcx-...`).

---

## Paso 3: Configuración del encaminamiento

Para que los recursos de ambas VPC puedan comunicarse, debemos actualizar sus tablas de rutas.

**Cada alumno debe realizar la configuración en su propia cuenta de AWS.**

### 1. Actualizar las tablas de rutas

Accede a **VPC Dashboard > Route Tables** y localiza la tabla de rutas asociada a la subred donde se encuentra tu instancia EC2.

Añade una nueva ruta con los siguientes parámetros:

- **Destination:** rango CIDR de la VPC de tu compañero/a.
- **Target:** identificador de la conexión VPC Peering creada (`pcx-...`).

Por ejemplo:

- El estudiante 1 añadirá una ruta hacia `10.71.0.0/16`, utilizando como destino la conexión de Peering.
- El estudiante 2 añadirá una ruta hacia `10.41.0.0/16`, utilizando la misma conexión de Peering.

De esta forma, cada VPC sabrá que el tráfico dirigido a la otra red debe circular a través de la conexión establecida.

### 2. Comprobar las rutas

Verificad que las dos tablas de rutas contienen las entradas correspondientes.

Por ejemplo:

**Tabla de rutas del estudiante 1:**

| Destination | Target |
|---|---|
| `10.41.0.0/16` | local |
| `10.71.0.0/16` | `pcx-...` |

**Tabla de rutas del estudiante 2:**

| Destination | Target |
|---|---|
| `10.71.0.0/16` | local |
| `10.41.0.0/16` | `pcx-...` |

Las entradas `local` son las rutas que AWS crea automáticamente para permitir la comunicación dentro de cada VPC.

> **Importante:** las rutas deben estar presentes en las tablas asociadas a las subredes de ambas instancias EC2. Si una VPC tiene varias subredes o tablas de rutas, no debemos dar por supuesto que todas utilizan la misma configuración.

---

## Paso 4: Configuración de los grupos de seguridad

Los grupos de seguridad (*Security Groups*) controlan el tráfico que puede entrar y salir de las instancias EC2.

Para realizar las pruebas de conectividad, debemos permitir el tráfico necesario entre ambas redes.

### 1. Permitir el tráfico ICMP

Cada alumno debe editar el grupo de seguridad de su instancia EC2 y añadir una regla de entrada que permita recibir tráfico ICMP desde la red de la otra VPC.

Por ejemplo:

- El estudiante 1 permitirá tráfico ICMP desde `10.71.0.0/16`.
- El estudiante 2 permitirá tráfico ICMP desde `10.41.0.0/16`.

Esto permitirá realizar pruebas de conectividad mediante el comando `ping`.

### 2. Permitir el tráfico SSH

Si queremos comprobar también la conexión mediante SSH (que SÍ queremos), debemos permitir el acceso al puerto TCP 22 desde la red de la otra VPC.

Por ejemplo:

- El estudiante 1 permitirá SSH desde `10.71.0.0/16`.
- El estudiante 2 permitirá SSH desde `10.41.0.0/16`.

Si las reglas de salida de los grupos de seguridad se mantienen en su configuración predeterminada, normalmente no será necesario modificarlas.

Recordemos que los grupos de seguridad son *stateful*: permiten automáticamente el tráfico de respuesta a una comunicación autorizada.

Por tanto, si una instancia inicia una conexión SSH hacia la otra, no es necesario abrir una regla de entrada SSH en la máquina que inicia la comunicación para recibir la respuesta.

> **Nota de seguridad:** las reglas anteriores permiten el tráfico desde toda la red de la otra VPC. En una infraestructura real convendría restringirlas, siempre que sea posible, a las direcciones IP o recursos que realmente necesiten comunicarse.

---

## Paso 5: Verificación de la conexión

Una vez configuradas las conexiones, las rutas y los grupos de seguridad, vamos a comprobar que las dos instancias EC2 pueden comunicarse utilizando sus direcciones IP privadas.

### 1. Acceder a las instancias

Cada alumno debe acceder a su propia instancia EC2 mediante el mecanismo de administración que haya configurado (SSH, EC2 Instance Connect o SSM Session Manager).

A partir de este momento, las pruebas se realizarán desde las propias instancias EC2, no desde los ordenadores personales.

### 2. Comprobar la conectividad mediante ping

Desde la instancia del estudiante 1, ejecuta:

`ping 10.71.1.X`

Sustituye la dirección por la IP privada real de la instancia del estudiante 2.

Comprueba que se reciben respuestas.

A continuación, realiza la operación inversa desde la instancia del estudiante 2:

`ping 10.41.1.X`

Anota los resultados obtenidos y comprueba que la comunicación funciona en ambos sentidos.

Si no se reciben respuestas, revisa las rutas y las reglas de los grupos de seguridad de las dos instancias.

### 3. Comprobar la conectividad mediante SSH

También podemos comprobar que es posible establecer una conexión SSH entre las dos instancias.

Para ello utilizaremos autenticación mediante claves SSH, sin intercambiar contraseñas ni claves privadas.

Cada alumno debe generar en su propia instancia un par de claves SSH:

`ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_peer`

El procedimiento generará dos archivos:

- `id_ed25519_peer`: clave privada, que debe permanecer exclusivamente en la instancia de su propietario.
- `id_ed25519_peer.pub`: clave pública, que podrá compartir con el compañero.

Cada alumno facilitará su clave pública al otro estudiante, que deberá incorporarla al archivo `~/.ssh/authorized_keys` de su instancia, respetando los permisos correspondientes.

Por ejemplo, para el usuario predeterminado de Amazon Linux:

`/home/ec2-user/.ssh/authorized_keys`

Una vez realizado este procedimiento, el estudiante 1 podrá conectarse a la instancia del estudiante 2 mediante:

`ssh -i ~/.ssh/id_ed25519_peer ec2-user@10.71.1.X`

Y el estudiante 2 podrá realizar la operación inversa utilizando su propia clave privada.

> **Importante:** nunca compartas tu clave privada. Solamente debes facilitar a tu compañero la clave pública.

Si la conexión funciona, habremos comprobado que es posible establecer una sesión SSH entre dos instancias alojadas en VPC diferentes, utilizando sus direcciones IP privadas.

### 4. Documentar los resultados

Recoge las evidencias de las pruebas realizadas:

- Capturas de las tablas de rutas.
- Capturas de las reglas de los grupos de seguridad.
- Resultado de las pruebas `ping`.
- Resultado de las pruebas SSH, si se han realizado.

Explica brevemente qué demuestra cada una de ellas.

---

## Paso 6: Análisis de las limitaciones de VPC Peering

Para terminar, vamos a reflexionar sobre una de las limitaciones más importantes de este servicio: la ausencia de encaminamiento transitivo.

Imaginemos que un tercer estudiante dispone de una VPC independiente y establece una conexión de Peering con la VPC del estudiante 1.

La situación sería la siguiente:

- VPC A: conectada mediante Peering con VPC B.
- VPC A: conectada mediante Peering con VPC C.

**Pregunta:** ¿Podría una instancia de la VPC B comunicarse con una instancia de la VPC C utilizando la VPC A como intermediaria?

No es necesario crear una tercera conexión ni desplegar nuevos recursos para responder a esta pregunta. Utiliza los conceptos estudiados y explica qué sucedería y por qué.

Indica también qué solución podríamos utilizar si necesitásemos que las tres VPC pudieran comunicarse entre sí sin establecer conexiones de Peering entre cada pareja.

---

## Paso 7: Limpieza de recursos

Para evitar costes innecesarios, cada alumno debe realizar las siguientes operaciones:

- Eliminar la conexión de **VPC Peering**.
- Eliminar las instancias EC2 creadas específicamente para esta práctica, si no se van a utilizar posteriormente.
- Comprobar que se han eliminado las conexiones de almacenamiento u otros recursos asociados que puedan generar costes.

**No eliminaremos las VPC ni las subredes**, porque las utilizaremos en prácticas posteriores.

> **Importante:** al eliminar la conexión de Peering, las rutas que habíamos añadido a las tablas de rutas no desaparecen automáticamente. Debemos eliminarlas manualmente para dejar la configuración de las VPC en un estado correcto.


&nbsp;

&nbsp;

&nbsp;

## Colofón
[![CC-BY-NC-SA](https://upload.wikimedia.org/wikipedia/commons/5/55/Cc_by-nc-sa_euro_icon.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es) 2026 [J. Garay](mailto:juliogaray.informatica@iespacomolla.es), [IES Poeta Paco Mollà](https://iespacomolla.es/), Alicante (España)
