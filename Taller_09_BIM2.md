# Clasificación frameworks de ambiente web
## Python
### django

**Ventajas**
* Trabajar bajo un patrón MVC (Modelo Vista Controlador), lo que permite un desarrollo ágil y reutilizable.
* Incorpora una amplia variedad de paquetes de librerías (más de 4000).
* Dispone de una inmensa comunidad de usuarios en internet.
* Incluye opciones de protección para las aplicaciones, por ejemplo, contra ataques de SQL injection o ataques XSS (cross site scripting).
* Proporciona una estructura de código autogenerado.
* Cuenta con panel de administración para bases de datos.

**Desventajas** 
* Extensa documentación.
* Realizar API rest.

**ORM**
* django ORM

**Instalación**
1. Descargamos Python de este enlace: https://www.python.org/downloads/.
2. Instalamos el paquete pip: pip install ipython.
3. Instalamos el framework django: python -m pip install Django.





### Flask

**Ventajas**
* Los desarrolladores que se preocupan por las buenas prácticas y el código "elegante".
* Los desarrolladores que quieran crear prototipos de forma rápida.
* Los desarrolladores que necesitan una aplicación independiente.
* Se adapta a cada proyecto instalando extensiones específicas para el mismo.
* Incluye servidor web propio para pruebas.
* El diseño minimalista de su estructura le permite ser rápido y con un gran desempeño.
* Cuenta con documentación extensa para el desarrollo de aplicaciones.
* Es muy sencillo de utilizar, por lo que es el indicado para empezar a programar con Python.
* Se integra con otras herramientas para incrementar sus funciones, como Jinja2 (motor de plantillas web) o SQLAlchemy (kit de herramientas SQL de código abierto).

**Desventajas** 
* Flask no contiene librerías integradas
* Se trata de un entorno que genera dificultades a la hora de realizar migraciones o pruebas unitarias. 
* Recurrir a un mapeo de objetos relacionales (ORM) externo para conectar con bases de datos.
* El sistema de autenticación de usuarios de Flask es muy básico.

**ORM**
* No posee un ORM.

**Instalación**
1. Descargamos Python de este enlace: https://www.python.org/downloads/.
2. Instalamos el paquete pip: pip install ipython.
3. Instalamos el framework Flask: sudo pip install Flask.





## JavaScript 

### React

**Ventajas**

* Desarrollo rentable.
* Entrega más rápida de proyectos de aplicaciones.
* Requiere equipos más pequeños.
* Función de recarga activa (Hot Reloading).
* Comunidad de desarrolladores activa.
* Excelente rendimiento de la aplicación.

**Desventajas** 

* Desafíos de compatibilidad y depuración.
* Aún necesita desarrolladores nativos.
* Depende de Facebook.
* La gestión de la memoria no es sobresaliente.
* Problemas con la licencia y la patente.
* Adopción lenta de las funciones más recientes.
* Componentes de desarrollo de terceros.

**ORM**

* Redux-ORM.

**Instalación**

1. Instalar Node JS. Aqui buscamos la página oficial de NodeJS y descargamos la version recomendada luego procedemos a realizar la instalación con simples clics.
2. Levantamos la ventana de Comando de Windows CMD y ejecutamos las siguientes instrucciones o comandos.
3. **node --version** (Verificamos la instalación).
4. **npm --version** (Verificamos que se haya instalado correctamente el gestor de dependencias de Javascript).
5. **npx create-react-app miaplicacion** (Con este comando iniciamos la instalación de un proyecto con React JS).
6. **cd miaplicacion**  (Ingresamos al directorio de la aplicación).
7. **npm start**  (Finalmente iniamos la compilación del proyecto para visualizarlo en un navegador web).

### VueJs

**Ventajas**
Vue.js tiene un tamaño de descarga muy pequeño, de unos 18 KB, que es excelente en comparación con otros frameworks de gran tamaño.
Componente de un solo archivo y legibilidad
Sistema de herramientas sólidas
Fácil de usar

**Desventajas** 
Complejidad de la reactividad
Barrera lingüística
Riesgos de exceso de flexibilidad


**ORM**
* Vuex ORM

**Instalación**
* Abra una línea de comando (es decir, Símbolo del sistema de Windows o PowerShell).
* Cree una nueva carpeta de proyecto: **mkdir** VueProjectse ingrese ese directorio: cd VueProjects.
* Instale Vue.js usando Node Package Manager (npm): **npm install vue**
* Verifique el número de versión que ha instalado usando el comando: vue --version.



**Documentación**

* https://programacion.net/articulo/los_4_frameworks_web_mas_populares_para_python_1069
* https://www.ilimit.com/blog/flask-vs-django/

* https://www.ilimit.com/blog/flask-vs-django/
* https://www.manualweb.net/flask/instalar-flask/
* https://www.epitech-it.es/flask-python/#:~:text=Principales%20ventajas%20de%20usar%20Flask&text=Tiene%20un%20depurador%20y%20soporte,posibilidad%20de%20integrar%20pruebas%20unitarias.

* https://blog.back4app.com/es/react-native-ventajas-y-desventajas-reveladas/
* https://codea.app/blog/instalar-react-js
* https://redux-orm.github.io/redux-orm/basics/react

* https://docs.microsoft.com/en-us/windows/dev-environment/javascript/vue-on-windows
* https://kinsta.com/es/blog/vue-js/
* https://ciberninjas.com/mejores-frameworks-javascript-devweb/#1-Angular