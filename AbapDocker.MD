Aquí tienes el documento en **Markdown (MD)**, con una estructura más clara, un tono agradable y profesional, explicaciones fluidas y bloques de código listos para copiar y ejecutar.

He mantenido el contenido técnico, organizado los pasos para facilitar el seguimiento y añadido advertencias visuales donde conviene tener especial cuidado. También he preparado el documento para que puedas guardarlo directamente como un archivo `.md` y visualizarlo en Visual Studio Code, GitHub, Obsidian o cualquier editor compatible con Markdown.

### Código Markdown del documento

Guarda el siguiente contenido con el nombre `tutorial-eclipse-adt-abap-cloud-trial.md`.

```
# 🚀 Tutorial: conectar Eclipse ADT al ABAP Cloud Developer Trial en Ubuntu

**De cero a tu entorno de desarrollo ABAP: conecta Eclipse, verifica tu sistema y prepárate para practicar ABAP, CDS y RAP.**

---

## 📋 Objetivo del tutorial

En esta guía aprenderás a conectar **Eclipse con ABAP Development Tools (ADT)** a tu instalación local de **SAP ABAP Cloud Developer Trial 2025**, que ya está funcionando en Docker sobre Ubuntu.

Al finalizar, tendrás tu entorno preparado para comenzar a desarrollar y experimentar con tecnologías del ecosistema ABAP.

A lo largo del tutorial veremos cómo:

- Comprobar que el contenedor Docker está funcionando correctamente.
- Verificar los recursos del equipo y el estado de los servicios.
- Configurar la resolución del nombre del servidor local.
- Comprobar los puertos necesarios para la conexión.
- Instalar o actualizar ABAP Development Tools en Eclipse.
- Crear un proyecto ABAP y establecer la conexión.
- Resolver los problemas de conexión más habituales.
- Incorporar datos de ejemplo para practicar CDS y RAP.
- Detener y volver a iniciar el sistema sin perder el trabajo.

> **Importante:** este entorno está pensado para aprendizaje y experimentación local. No crea una instancia de SAP BTP ni permite desplegar aplicaciones en ella automáticamente. Para trabajar con ABAP Environment en BTP necesitarás una instancia independiente.

---

## 🧭 1. Conoce tu entorno de desarrollo

Antes de empezar, conviene entender qué componentes forman parte de tu instalación y cómo se relacionan entre sí.

Tu contenedor incluye un servidor **AS ABAP** y una base de datos **SAP HANA**.

Aunque ambos componentes trabajan juntos, desde Eclipse ADT debes conectarte al servidor ABAP, no directamente a la base de datos HANA.

Por este motivo, el asistente adecuado para tu instalación local es:

**File → New → ABAP Project → Custom Application Server**

No necesitas crear un proyecto de HANA ni utilizar el asistente `ABAP Cloud Project`, que está destinado a conectarse a un sistema ABAP Environment en SAP BTP.

La documentación del trial de Docker presenta esta solución como un entorno para aprendizaje, pruebas y demostraciones.

### Diferencias entre el trial local y SAP BTP

|-----------------------------|-------------------------------------|---------------------------------------------------------|
| Característica              | Trial local en Docker               | ABAP Environment en SAP BTP                             |
|-----------------------------|-------------------------------------|---------------------------------------------------------|
| Tipo de conexión en Eclipse | ABAP Project                        | ABAP Cloud Project                                      |
| Destino                     | Servidor ABAP local                 | Instancia de servicio ABAP en BTP                       |
| Infraestructura             | Tu equipo Ubuntu                    | Infraestructura de SAP BTP                              |
| Base de datos               | SAP HANA del entorno local          | Base de datos administrada por el servicio              |
| Desarrollo ABAP             | Sí, según las capacidades del trial | Sí, según las capacidades de la instancia               |
| Despliegue en BTP           | No automáticamente                  | Dentro de las capacidades y autorizaciones del servicio |
|-----------------------------|-------------------------------------|---------------------------------------------------------|

Con el trial podrás practicar tecnologías como **ABAP, Core Data Services (CDS) y RESTful ABAP Programming Model (RAP)**, dentro de las funcionalidades disponibles en esta versión.

Sin embargo, no obtendrás automáticamente una subcuenta de BTP, servicios administrados ni un destino para desplegar allí tus aplicaciones.

---

## 🔍 2. Comprueba el estado del contenedor Docker

El entorno que estás utilizando ya tiene creado el contenedor `a4h` y ha comenzado el proceso de arranque de SAP HANA.

Por tanto, antes de hacer cualquier otra cosa, vamos a comprobar que el sistema sigue funcionando correctamente.

### 2.1. Verifica que el contenedor está activo

Abre una terminal de Ubuntu y ejecuta:
```

docker ps --filter name=a4h

```

Si el contenedor aparece en la lista, comprueba que su estado sea `Up`.

**No ejecutes `docker run` si el contenedor ya existe.** Ese comando crea un contenedor nuevo y no es el procedimiento habitual para iniciar uno que ya tienes.

### 2.2. Revisa los registros de arranque

Para seguir los mensajes del sistema en tiempo real, ejecuta:
```

docker logs --tail 100 -f a4h

```

Espera a que los servicios terminen de iniciarse.

Un mensaje que indica que el arranque ha finalizado es:
```

**\* All services have been started.**\*

```

Puedes salir de la visualización de los registros con `Ctrl + C`. Esto detiene el seguimiento de los mensajes, no el contenedor.

Ten presente que el estado `Up` de Docker no garantiza por sí solo que todos los servicios de ABAP y HANA estén listos.

### 2.3. Comprueba que el puerto HTTP responde

Ejecuta:
```

timeout 3 bash -c '\</dev/tcp/127.0.0.1/50000'  && echo 'Puerto 50000 accesible'  || echo 'Puerto 50000 todavía no responde'

```

Si aparece `Puerto 50000 accesible`, significa que se ha podido establecer una conexión TCP con ese puerto.

Esto es una buena señal, aunque no confirma por sí solo que el servidor ABAP haya terminado de arrancar.

---

## 💻 3. Verifica los recursos de Ubuntu

SAP HANA necesita recursos suficientes para funcionar correctamente. Antes de comenzar a trabajar con Eclipse, conviene comprobar cuánta memoria y cuánto espacio de almacenamiento están disponibles.

Como referencia, la documentación utilizada para esta instalación indica los siguientes valores:

|---------------------|-----------------------|
| Recurso             | Referencia            |
|---------------------|-----------------------|
| CPU                 | 4 núcleos como mínimo |
| Memoria RAM         | 16 GB como mínimo     |
| Memoria recomendada | 32 GB                 |
| Espacio en disco    | 150 GB                |
|---------------------|-----------------------|

Los requisitos reales pueden variar según la versión del trial, la configuración de Docker y la carga de trabajo.

### 3.1. Comprueba la memoria disponible

Ejecuta:
```

free -h

```

Este comando muestra la memoria total, la memoria utilizada, la disponible y la memoria de intercambio.

Ahora comprueba la memoria que Docker detecta:
```

docker info --format 'Memoria que ve Docker: {{.MemTotal}} bytes'

```

También puedes consultar dónde almacena Docker sus datos:
```

docker info --format 'Directorio de Docker: {{.DockerRootDir}}'

```

### 3.2. Comprueba el espacio disponible

Para revisar el espacio libre de la raíz del sistema:
```

df -h /

```

Para revisar el espacio disponible en el sistema de archivos que contiene los datos de Docker:
```

df -h "$(docker info --format '{{.DockerRootDir}}')"

```

Finalmente, comprueba si tienes memoria de intercambio configurada:
```

swapon --show

```

### 3.3. ¿Qué ocurre si Docker detecta menos memoria?

En las comprobaciones anteriores se documentó una diferencia entre las lecturas de memoria del equipo y la memoria que Docker detectaba: Docker mostraba aproximadamente **23,14 GiB**, mientras que las lecturas compartidas del equipo sumaban 48 GB.

Si observas una diferencia similar, utiliza los comandos anteriores para comprobar los valores actuales.

La memoria de intercambio (*swap*) puede ayudar a evitar que el sistema cierre procesos cuando la RAM escasea, pero no sustituye a la memoria física.

**Consejo:** antes de empezar a desarrollar, procura que el sistema haya terminado de arrancar y que el consumo de CPU y memoria se haya estabilizado.

---

## 🌐 4. Configura el nombre del servidor local

El contenedor utiliza el nombre de host:
```

vhcala4hci

```

Como Eclipse se ejecutará en el mismo equipo Ubuntu que aloja el contenedor, necesitamos que ese nombre se resuelva a la dirección local `127.0.0.1`.

### 4.1. Comprueba si el nombre ya está configurado

Ejecuta:
```

getent hosts vhcala4hci

```

Si el comando devuelve una dirección IP, revisa que sea `127.0.0.1`.

Una salida válida sería:
```

127.0.0.1 vhcala4hci

```

### 4.2. Añade la entrada si es necesario

Si el comando no devuelve ninguna dirección, añade el nombre al archivo `/etc/hosts`:
```

echo '127.0.0.1 vhcala4hci' | sudo tee -a /etc/hosts

```

Introduce tu contraseña de Ubuntu si el sistema la solicita.

A continuación, vuelve a ejecutar:
```

getent hosts vhcala4hci

```

La salida debe incluir tanto `127.0.0.1` como `vhcala4hci`.

Esta configuración permite que Eclipse encuentre el servidor mediante el nombre esperado por el entorno.

> **Nota:** añade la entrada solamente si no existe ya una configuración equivalente. Así evitarás duplicar líneas innecesariamente en `/etc/hosts`.

---

## 🔌 5. Comprueba los puertos publicados por Docker

Para establecer la conexión HTTP de ADT con el servidor ABAP local, el puerto principal de este tutorial es el **50000**.

### 5.1. Consulta los puertos del contenedor

Ejecuta:
```

docker port a4h

```

Este comando muestra los puertos del contenedor que Docker ha publicado en el equipo anfitrión.

También puedes comprobar qué puertos están escuchando en Ubuntu:
```

ss -lnt | grep -E ':(3200|3300|50000|50001)\\b'

```

### 5.2. Puertos relevantes del entorno

|---------|-----------------------------------------------|
| Puerto  | Uso                                           |
|---------|-----------------------------------------------|
| `3200`  | SAP GUI, instancia `00`                       |
| `3300`  | RFC, instancia `00`                           |
| `8443`  | SAP Cloud Connector                           |
| `30213` | SAP HANA MDC                                  |
| `50000` | HTTP de AS ABAP; principal para comprobar ADT |
| `50001` | HTTPS de AS ABAP                              |
|---------|-----------------------------------------------|

Para conectar Eclipse con el servidor ABAP local no necesitas iniciar SAP Cloud Connector ni establecer una conexión directa con HANA.

El tutorial utiliza publicaciones de puertos vinculadas a `127.0.0.1`, lo que limita su acceso a la propia máquina anfitriona.

### 5.3. ¿Qué ocurre si el puerto 50000 no está publicado?

Si el contenedor se creó sin publicar el puerto `50000`, no bastará con modificar la configuración de Eclipse.

En ese caso, tendrás que revisar la configuración de red del contenedor y determinar cómo habilitar la conectividad sin perder los datos existentes.

**No elimines ni recrees el contenedor sin comprobar antes cómo se almacenan tus datos y cómo conservarlos.**

---

## 🛠️ 6. Instala o actualiza ABAP Development Tools en Eclipse

Una vez que el servidor esté funcionando, el siguiente paso consiste en preparar Eclipse.

La documentación utilizada para este tutorial toma como referencia:

- **Eclipse 2026-09 (4.41)**.
- Java de 64 bits, versión **21 o 25**.
- El complemento **ABAP Development Tools (ADT)**.

Comprueba que tu versión de Eclipse y Java sean compatibles con la versión de ADT que vas a instalar.

### 6.1. Abre el asistente de instalación

En Eclipse, sigue esta ruta:

**Help → Install New Software…**

En el campo `Work with`, introduce el sitio de actualización oficial de ADT compatible con tu versión de Eclipse.

Espera a que Eclipse cargue los componentes disponibles.

### 6.2. Instala ADT

Cuando aparezcan las opciones:

1. Selecciona **ABAP Development Tools**.
2. Continúa con el asistente de instalación.
3. Acepta las condiciones de licencia cuando corresponda.
4. Finaliza la instalación.
5. Reinicia Eclipse si te lo solicita.

Si ya tienes ADT instalado, comprueba que esté habilitado y que funcione correctamente antes de continuar.

> **Recomendación:** utiliza la documentación oficial de SAP para obtener la dirección actual del sitio de actualización. No conviene copiar una URL de instalación sin comprobar que corresponda a la versión de Eclipse utilizada.

---

## 🧩 7. Crea el proyecto ABAP en Eclipse

¡Ya estamos cerca!

Con Docker funcionando, el nombre del servidor configurado y ADT instalado, podemos crear el proyecto que conectará Eclipse con tu sistema local.

### 7.1. Abre el asistente de proyectos

En Eclipse, selecciona:

**File → New → ABAP Project**

En el asistente, selecciona la opción para conectarte a un servidor de aplicaciones ABAP.

El tipo de conexión que necesitas es:

**Custom Application Server**

No selecciones un proyecto de HANA ni cambies al asistente `ABAP Cloud Project`.

### 7.2. Introduce los datos del servidor

Completa los campos con los siguientes valores:

|--------------------|-----------------------------|
| Campo              | Valor                       |
|--------------------|-----------------------------|
| System ID          | `A4H`                       |
| Connection Type    | `Custom Application Server` |
| Application Server | `vhcala4hci`                |
| Instance Number    | `00`                        |
|--------------------|-----------------------------|

Comprueba que el nombre del servidor esté escrito exactamente como aparece en la tabla.

### 7.3. Desactiva SNC

En la pantalla de conexión, busca la opción:

`Activate Secure Network Communication (SNC)`

**Desmárcala** para esta conexión local.

El procedimiento descrito en este tutorial no configura SNC. Al desactivar esta opción, los campos relacionados con SNC, como `SNC Name`, dejarán de ser necesarios.

Cuando hayas revisado los datos, pulsa **Next**.

### 7.4. Introduce las credenciales de acceso

En la pantalla de inicio de sesión, introduce los siguientes valores correspondientes al trial local de 2025:

|----------|-------------------|
| Campo    | Valor             |
|----------|-------------------|
| Client   | `001`             |
| User     | `DEVELOPER`       |
| Password | `ABAPtr2025#SP00` |
|----------|-------------------|

El cliente `001` es el indicado para el desarrollo en este entorno. El cliente `000` se reserva para determinadas tareas administrativas.

Estas credenciales corresponden al sistema de práctica descrito en el tutorial. Si tu instalación utiliza otras credenciales, emplea las configuradas para tu propio entorno.

**Importante:** utiliza estas credenciales exclusivamente en el trial local. No las reutilices en sistemas de producción.

### 7.5. Finaliza la conexión

Revisa los datos introducidos y completa el asistente.

Si todo está configurado correctamente, Eclipse establecerá la conexión con el servidor ABAP y podrás acceder al proyecto desde el entorno de desarrollo.

---

## ✅ 8. Comprueba que la conexión funciona

Una vez finalizado el asistente, busca el proyecto en la vista **Project Explorer**.

Si aparece correctamente, es una buena señal de que la conexión se ha establecido.

Si Eclipse solicita autenticación, introduce de nuevo el cliente, usuario y contraseña correspondientes al trial.

### 8.1. Solución de problemas habituales

Si no puedes conectar, revisa los siguientes puntos en orden.

#### Problema 1. El contenedor no está activo

Comprueba su estado:
```

docker ps --filter name=a4h

```

Si no está funcionando, revisa su estado y los procedimientos de inicio antes de continuar.

#### Problema 2. El nombre del servidor no se resuelve

Ejecuta:
```

getent hosts vhcala4hci

```

Comprueba que la salida incluya:
```

127.0.0.1 vhcala4hci

```

Si no aparece, vuelve al apartado 4.

#### Problema 3. El puerto HTTP no está escuchando

Ejecuta:
```

ss -lnt | grep ':50000'

```

Si no obtienes resultados, revisa los puertos publicados por Docker y confirma que el servidor haya terminado de arrancar.

#### Problema 4. SNC sigue activado

Regresa a la configuración de conexión y comprueba que la opción `Activate Secure Network Communication` esté desmarcada.

#### Problema 5. ABAP todavía está arrancando

Consulta los registros:
```

docker logs --tail 100 -f a4h

```

Espera a que los servicios terminen de iniciarse y vuelve a intentarlo.

#### Problema 6. Las credenciales no funcionan

Comprueba los valores de:

- Cliente: `001`.
- Usuario: `DEVELOPER`.
- Contraseña: la configurada para tu trial.

Si las credenciales predeterminadas no funcionan, verifica la documentación correspondiente a la imagen y versión de tu instalación.

> **Recuerda:** un error de conexión de ADT no se soluciona cambiando el proyecto a una conexión directa con HANA. Eclipse necesita conectarse al servidor ABAP.

---

## 📚 9. Añade datos de ejemplo para practicar CDS y RAP

Con el proyecto conectado, ya puedes comenzar a explorar el entorno ABAP.

Sin embargo, antes de empezar a crear modelos de datos o servicios, conviene comprobar si tu sistema incluye tablas de demostración con registros.

No des por hecho que las tablas de ejemplo están instaladas y contienen datos.

Una alternativa es utilizar el **ABAP Flight Reference Scenario**, un escenario de referencia de SAP que proporciona objetos y datos de ejemplo para practicar diferentes tecnologías ABAP.

### 9.1. Comprueba la versión de AS ABAP

Antes de importar el escenario, identifica la versión de tu sistema.

Este paso es importante porque las ramas del repositorio pueden estar diseñadas para entornos diferentes.

La documentación del repositorio identifica la rama:

`ABAP-platform-2025`

para:

`AS ABAP 8.16`

Consulta siempre el README de la rama correspondiente a tu sistema antes de importar los objetos.

No selecciones automáticamente una rama destinada a SAP BTP o SAP S/4HANA Cloud, public edition, porque puede utilizar requisitos y configuraciones diferentes.

### 9.2. Flujo general de instalación

Los nombres exactos de los paquetes, objetos y clases generadoras pueden variar según la versión del escenario.

Por ello, utiliza el README de la rama elegida como referencia principal.

El procedimiento general es el siguiente:

1. Instala el complemento **abapGit para ADT** siguiendo las instrucciones oficiales.
2. En ADT, crea el paquete de destino que indique el README.
3. Abre la vista de repositorios de abapGit desde:

   **Window → Show View → Other…**

4. Selecciona la vista **abapGit Repositories**.
5. Utiliza la opción para añadir o clonar el repositorio del Flight Reference Scenario.
6. Selecciona la rama correspondiente a tu versión de AS ABAP.
7. Indica el paquete de destino apropiado.
8. Importa los objetos del repositorio.
9. Activa los objetos que hayan quedado inactivos.
10. Ejecuta la clase generadora de datos indicada en la documentación de esa rama.

### 9.3. Genera los datos de demostración

La documentación del escenario describe cómo generar los datos mediante una clase específica.

Según la rama y las instrucciones correspondientes, la ejecución puede realizarse mediante:

**Run As → ABAP Console Application**

o con la tecla:

`F9`

No ejecutes una clase generadora hasta confirmar que es la indicada para tu versión del escenario.

En algunas ramas, como las orientadas a entornos cloud, se documenta la activación de objetos y la ejecución de la clase generadora con `F9`. Para el trial local, sigue específicamente las instrucciones de la rama de plataforma que corresponda a tu sistema.

### 9.4. Precauciones con los paquetes de ejemplo

Respeta siempre el paquete de destino y el espacio de nombres indicados en el README.

Para tus propios ejercicios, utiliza un paquete independiente.

Esto te ayudará a mantener separados los objetos importados del escenario de referencia y los desarrollos que vayas creando durante el aprendizaje.

**Consejo:** una vez que tengas los datos de ejemplo, podrás utilizarlos como base para experimentar con modelos CDS, entidades de negocio y servicios RAP, según las capacidades disponibles en tu versión de AS ABAP.

---

## ⏹️ 10. Detén y vuelve a iniciar el sistema

Cuando termines de trabajar, conviene detener el contenedor de manera controlada.

Esto permite que los servicios dispongan de tiempo para cerrar correctamente y guardar sus datos.

### 10.1. Detén el contenedor

Ejecuta:
```

docker stop -t 7200 a4h

```

El valor `7200` establece un tiempo de espera de hasta 7200 segundos antes de que Docker fuerce la detención del contenedor.

Este tiempo prolongado resulta útil en entornos con bases de datos que necesitan completar tareas de cierre.

### 10.2. Inicia el mismo contenedor

Cuando quieras volver a trabajar, utiliza:
```

docker start -ai a4h

```

Este comando inicia el contenedor existente y conecta tu terminal a su proceso principal.

Después, puedes seguir el arranque desde otra terminal con:
```

docker logs --tail 100 -f a4h

```

Espera nuevamente a que los servicios hayan terminado de iniciarse antes de conectar Eclipse.

### 10.3. Conserva tus desarrollos

Ten presentes estas recomendaciones:

- No utilices `docker run` para el arranque cotidiano de un contenedor existente.
- No elimines el contenedor si quieres conservar los objetos y datos que contiene.
- Comprueba cómo se almacenan los datos antes de modificar o recrear la configuración.
- Mantén copias de seguridad de los desarrollos importantes.
- Utiliza Git o abapGit cuando corresponda para gestionar tus objetos y repositorios.

**La idea es sencilla:** detener el contenedor no significa que debas crear uno nuevo la próxima vez que quieras practicar.

---

## 🐳 11. Referencia para una instalación nueva

> **⚠️ Atención:** esta sección es únicamente una referencia para crear el entorno desde cero. No ejecutes el siguiente comando si el contenedor `a4h` ya existe y contiene tu sistema.
>
> Crear un contenedor nuevo no equivale a iniciar el que ya tienes. Antes de modificar una instalación existente, asegúrate de conservar sus datos y configuraciones.

El siguiente comando utiliza la imagen del trial 2025 y publica los puertos en la interfaz local del equipo anfitrión.
```

docker run --stop-timeout 3600 -it  --name a4h  --hostname vhcala4hci  --sysctl kernel.shmmni=32768  --ulimit nofile=1048576:1048576  -p 127.0.0.1:3200:3200  -p 127.0.0.1:3300:3300  -p 127.0.0.1:8443:8443  -p 127.0.0.1:30213:30213  -p 127.0.0.1:50000:50000  -p 127.0.0.1:50001:50001  sapse/abap-cloud-developer-trial:2025  -agree-to-sap-license

```

### 11.1. ¿Qué hace este comando?


|-----------------------------------------|------------------------------------------------------------|
| Parámetro                               | Función                                                    |
|-----------------------------------------|------------------------------------------------------------|
| `--name a4h`                            | Asigna el nombre `a4h` al contenedor                       |
| `--hostname vhcala4hci`                 | Configura el nombre de host esperado por el entorno        |
| `--stop-timeout 3600`                   | Establece un tiempo de espera prolongado para la detención |
| `--sysctl kernel.shmmni=32768`          | Configura el parámetro de memoria compartida indicado      |
| `--ulimit nofile=1048576:1048576`       | Configura el límite de archivos abiertos                   |
| `-p 127.0.0.1:PUERTO:PUERTO`            | Publica el puerto en la interfaz local del equipo          |
| `sapse/abap-cloud-developer-trial:2025` | Especifica la imagen del trial                             |
| `-agree-to-sap-license`                 | Acepta la licencia mediante el parámetro indicado          |
|-----------------------------------------|------------------------------------------------------------|

Los puertos se publican en `127.0.0.1` para evitar exponerlos directamente en las interfaces de red externas del equipo anfitrión.

Ten en cuenta que esta configuración limita la publicación de esos puertos, pero no sustituye otras medidas de seguridad que puedan ser necesarias en tu entorno.

---

## ⚙️ 12. Parámetros del sistema Ubuntu

La documentación de esta instalación también contempla ajustes del kernel relacionados con el funcionamiento del entorno.

En concreto, se mencionan los parámetros:

- `vm.max_map_count`
- `fs.aio-max-nr`

Estos ajustes forman parte de la preparación del host para la instalación descrita.

### 12.1. Aplica la configuración indicada

El siguiente bloque reproduce los ajustes propuestos para esa instalación:
```

sudo sed -i 's/^vm.max_map_count=1048576$/# vm.max_map_count=1048576/'  /etc/sysctl.d/10-map-count.conf

sudo tee /etc/sysctl.d/99-z-abap-trial.conf \>/dev/null \<\<'EOF' vm.max_map_count=2147483647 fs.aio-max-nr=18446744073709551615 EOF

sudo sysctl --system sysctl vm.max_map_count fs.aio-max-nr

```

### 12.2. Comprueba los valores

Después de aplicar la configuración, el valor esperado de `vm.max_map_count`, según la documentación de esta instalación, es:
```

vm.max_map_count = 2147483647

```

El comando final también muestra el valor de `fs.aio-max-nr`.

**Importante:** estos comandos modifican la configuración del sistema operativo. Antes de ejecutarlos, revisa los valores existentes y confirma que la configuración corresponde a tu versión y a las necesidades de tu instalación.

No necesitas repetir estos ajustes si ya están aplicados y el sistema arranca correctamente.

---

## ☑️ 13. Lista final de verificación

Antes de dar por terminado el proceso, repasa esta lista.

### Preparación del entorno

- [ ] El contenedor `a4h` está activo.
- [ ] Los servicios de ABAP y HANA han terminado de arrancar.
- [ ] El nombre `vhcala4hci` resuelve a `127.0.0.1`.
- [ ] Docker ha publicado el puerto `50000`.
- [ ] El equipo dispone de recursos suficientes para trabajar con el trial.

### Configuración de Eclipse

- [ ] Eclipse y Java son compatibles con la versión de ADT instalada.
- [ ] ABAP Development Tools está instalado y habilitado.
- [ ] He creado un **ABAP Project**.
- [ ] He seleccionado **Custom Application Server**.
- [ ] He configurado el identificador `A4H`.
- [ ] He introducido el servidor `vhcala4hci`.
- [ ] He establecido la instancia `00`.
- [ ] He desactivado **Activate Secure Network Communication (SNC)**.
- [ ] He utilizado el cliente y las credenciales correspondientes a mi trial.
- [ ] El proyecto aparece correctamente en Project Explorer.

### Datos de ejemplo y mantenimiento

- [ ] He comprobado la versión de AS ABAP antes de importar el Flight Reference Scenario.
- [ ] He seleccionado la rama compatible con mi sistema.
- [ ] He seguido las instrucciones de su README para importar y activar los objetos.
- [ ] He identificado la clase generadora de datos correcta, si necesito datos de demostración.
- [ ] Sé cómo detener y volver a iniciar el contenedor existente.
- [ ] Tengo un plan para conservar mis desarrollos importantes.

---

## 🎉 14. ¡Tu entorno está listo para practicar ABAP!

Si has completado los pasos anteriores, Eclipse ADT debería estar conectado al servidor ABAP local de tu instalación de SAP ABAP Cloud Developer Trial 2025.

A partir de aquí, puedes comenzar a explorar el entorno y avanzar progresivamente hacia tecnologías como:

- **ABAP:** lógica de negocio y programación del lado del servidor.
- **CDS:** modelado de datos y definición de vistas y entidades.
- **RAP:** desarrollo de aplicaciones y servicios empresariales.
- **abapGit:** gestión de objetos ABAP mediante repositorios Git.
- **Flight Reference Scenario:** datos y objetos de ejemplo para practicar, siempre que sean compatibles con tu versión.

Mi recomendación es empezar con pequeños ejercicios, comprobar cómo se comportan los objetos y guardar los desarrollos importantes desde el principio.

De esta manera podrás aprender de forma ordenada, experimentar con seguridad y aprovechar mejor tu entorno local.

### Un último recordatorio

Tu trial local es un excelente laboratorio para aprender, pero permanece separado de SAP BTP.

Si más adelante quieres trabajar con una instancia real de **ABAP Environment en SAP BTP**, tendrás que disponer de esa instancia y configurar una conexión independiente en Eclipse mediante **ABAP Cloud Project**.

**¡Buen aprendizaje y mucho éxito con tus primeros desarrollos ABAP!**
```

---

## Cómo guardar el documento

1. Abre Visual Studio Code, un editor de texto o tu editor Markdown favorito.
2. Crea un archivo nuevo.
3. Copia el contenido del bloque anterior, incluyendo el encabezado `# 🚀 Tutorial...`, pero **sin copiar las cuatro comillas invertidas que delimitan el bloque exterior**.
4. Guarda el archivo como `tutorial-eclipse-adt-abap-cloud-trial.md`.
5. Si utilizas Visual Studio Code, instala una extensión de vista previa de Markdown si lo necesitas y abre la vista previa con `Ctrl + Shift + V`.

### Recomendación antes de publicarlo

He conservado los datos técnicos y los comandos que compartiste, pero hay dos detalles que conviene revisar antes de distribuir el documento:

- **Enlaces de referencia:** el texto original contiene marcadores como `<citation src="1"></citation>` y `<citation src="6,11"></citation>`. No son referencias Markdown convencionales, por lo que no los he convertido en enlaces ficticios. Para una versión publicable, convendría añadir los enlaces oficiales de SAP y al repositorio del Flight Reference Scenario.
- **Configuración de infraestructura:** los comandos de Docker y los parámetros del kernel se han mantenido como referencia, pero no deben aplicarse indiscriminadamente a instalaciones existentes. En particular, conviene verificar los parámetros del sistema operativo y los requisitos de la imagen que estés utilizando.

El resultado es un documento estructurado, fácil de leer y pensado para acompañar al usuario desde la comprobación inicial del contenedor hasta su primera conexión con Eclipse ADT.
