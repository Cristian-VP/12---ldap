# Práctica 12 – Servicio LDAP con Docker Compose

## Introducción y Objetivos
El objetivo principal de esta práctica es implementar un servicio de directorio centralizado basado en el protocolo LDAP (Lightweight Directory Access Protocol) utilizando OpenLDAP (`slapd`). 
A diferencia de un entorno virtualizado convencional, este proyecto se ha desarrollado enteramente haciendo uso de **Docker Compose**. Para ello, se ha creado un contenedor a medida basado en Ubuntu 22.04 que proporciona todos los servicios básicos necesarios (OpenSSH, servidor web Apache2, y las herramientas de cortafuegos UFW).

El servicio LDAP permite almacenar información organizacional de forma jerárquica (usuarios, grupos y datos corporativos) actuando como base de datos central unida a la red corporativa. Además, se integrará con el servidor web Apache, demostrando que una página o directorio web puede solicitar credenciales y autenticarlas automáticamente comprobándolas contra nuestro propio servidor LDAP, prohibiendo el acceso a visitantes no autorizados.

---

## Fase 1: Instalación de LDAP y Configuración Básica
Para arrancar el proyecto, era esencial proveer de la paquetería correspondiente a nuestro contenedor limpio y afianzar las bases de la seguridad perimetral del sistema.
1. Se actualizaron los repositorios locales (`apt update && apt upgrade`) para dotar al entorno de estabilidad con las últimas paqueterías.
2. Se procedió a instalar `slapd` (el motor y demonio oficial de OpenLDAP) y `ldap-utils` (el conjunto de herramientas para realizar consultas e inserciones como `ldapsearch` y `ldapadd`).
3. Se simuló un entorno seguro definiendo políticas mediante el cortafuegos `ufw`, autorizando el acceso exclusivamente al puerto de administración SSH (22) y el puerto de conexiones nativas por directorio LDAP (389 en texto plano).

![Actualización del entorno](evidencias/fase1_01_update.png)
![Instalación de paquetes](evidencias/fase1_02_install.png)
![Estado del cortafuegos](evidencias/fase1_03_ufw_status.png)
![Estado del servicio slapd](evidencias/fase1_o4_slapd_status.png)

## Fase 2: Configuración del Dominio (Base DN y OUs)
Un directorio LDAP requiere una estructura de dominio base a partir de la cual generar ramificaciones ordenadas y centralizadas. Dichas particiones organizativas se definen por sus Componentes de Dominio (dc).
1. Utilizamos la herramienta auxiliar `dpkg-reconfigure slapd` para indicar de manera permanente que nuestra entidad debía denominarse "dawserver" y nuestro identificador y dominio base debía ser `dc=dawserver,dc=com`. Como punto crítico de este apartado, se evitó la injerencia innata de Docker neutralizando transitoriamente el script de control restrictivo (`policy-rc.d`) para permitir que la base de datos reemplazara la pre-configuración.
2. A continuación, se implementó bajo código el registro fundamental (`base.ldif`), logrando instanciar dos Unidades Organizativas (OUs) en cascada relativas al dominio central: `ou=usuarios` y `ou=grupos`.
3. Validamos la correcta inserción lanzando un rastreo general mediante `ldapsearch -b` desde su base jerárquica de modo que pudiéramos leer semánticamente los alojamientos recién creados.

![Reconfiguración del dominio LDAP](evidencias/fase2_01_reconfigure.png)
![Anexo de organización y OUs](evidencias/fase2_02_ldapadd_base.png)
![Búsqueda básica tras inicializar la estructura](evidencias/fase2_03_ldapsearch_base.png)

## Fase 3: Creación de Usuarios y Grupos
Teniendo nuestra jerarquía principal asentada, procedimos a crear identidades lógicas que permitiesen la validación cruzada.
1. Se programó el script `usuarios_grupos.ldif` para unificar bajo el bloque de grupos la entidad `alumnos` de valor GID 10000. Seguidamente se adjuntaron atributos estructurales extensos para asentar a tres usuarios ficticios (user1, user2 y user3) dentro de la OU de usuarios y emparejarlos en el grupo.
2. Estos perfiles formales se cargaron y volcaron usando de puente `ldapadd`, acudiendo adicionalmente a restablecer en modo texto plano sin esquematizar sus credenciales directas para sortear encriptaciones hash inmanentes de tipo SSHA, favoreciendo la simplicidad del test inter-aplicación.
3. Se comprobaron las ramas en el repositorio con un rastreo de filtro cerrado individual (búsqueda puntual del `uid=user1`).

![Creación de grupo y usuarios](evidencias/fase3_01_add_users.png)
![Filtro de búsqueda por UID user1](evidencias/fase3_02_ldapsaerch_filter.png)

## Fase 4: Integración LDAP con Apache
Dado que LDAP destaca enormemente por servir de pasarela de seguridad modular para herramientas de terceros, dotamos al portal en servidor Web con blindaje frente a externos.
1. Modificamos administrativamente el despliegue del binario principal de Apache añadiendo dependencias vinculantes de capa, siendo invocados los módulos complementarios `authnz_ldap` y `ldap`.
2. Para representar el escenario, ubicamos un pequeño y secreto portal en la ruta persistente `/var/www/html/privado`.
3. Finalmente, se inyectaron directivas limitantes de Directorio (`<Directory>`) directamente al perfil troncal genérico de `000-default.conf`. Con la pauta base configurada en `AuthBasicProvider ldap` ligada y mapeada directamente a nuestra base de OpenLDAP sobre la línea `ldap://127.0.0.1:389/`, ordenamos al demonio Apache2 impedir toda resolución sin unas credenciales legítimas alojadas en la organización `ou=usuarios`.

![Configuración e integración del VirtualHost de Apache](evidencias/fase4_01_apache_config.png)

## Fase 5: Pruebas desde Cliente y Captura de Tráfico
La última tarea sirvió de auditoría completa de seguridad, confirmando punto por punto el entorno de peticiones y respuestas.
1. **Comprobación Interna:** Desde la propia consola interactiva, el comando directo y unificador `ldapwhoami` autenticó explícitamente en formato plano presentándose como `user1`, respondiendo certeramente con éxito al enlace.
2. **Reclamación Apache HTTP:** Externamente, acudiendo por IP local de entorno puente al puerto publicado de Docker Compose (`localhost:8080/privado`), simulamos de visitante en un navegador y experimentamos el bloqueo lógico pop-up deteniendo el flujo HTTP estándar.
3. **Pase web por LDAP:** Aportando el perfil de `user1` de este proyecto, visualizamos exitosamente el recurso solicitado de Apache en respuesta a la resolución positiva emitida entre él y su interconector LDAP.
4. **Demostración de Señal por Sniffer:** Monitorizando en el interior del nodo con el paquete observador `tcpdump -i lo port 389 -A`, atestiguamos todo el proceso visualizando de primera mano (al carecer nuestro LDAP de políticas de encriptación TLS activas) las cabeceras emitidas, comprobando que las credenciales fluyeron en tráfico claro entre los servicios, probando la asertividad y veracidad conceptual de este despliegue bidireccional.

![Conexión directa interna ldapwhoami](evidencias/fase5_01_ldapwhoami.png)
![Aviso del navegador para autenticar](evidencias/fase5_02_apache_login.png)
![Acceso permitido en Apache](evidencias/fase5_03_apache_success.png)
![Monitorización de tráfico intermedio](evidencias/fase5_04_wireshark_ldap.png)
