# Sprint 2

## Retrospectiva del sprint 1

![image](https://github.com/santiagoalarc/frontVynils/assets/139934363/f9a99aa5-a504-4bef-95da-ca8e68ed114d)

https://miro.com/app/board/uXjVKLrXML4=/?share_link_id=225344026390

En la ceremonia de retrospectiva, hemos alcanzado conclusiones positivas sobre nuestro trabajo en equipo. Estamos satisfechos al constatar que hemos logrado el cumplimiento de nuestros compromisos. Este éxito se debe en gran medida a la excelente organización del tiempo y al apoyo transversal que hemos recibido por parte de todos los integrantes del equipo. Reconocemos el esfuerzo y la colaboración de cada uno, lo cual ha sido fundamental para alcanzar nuestros objetivos.

Como parte de nuestro proceso de mejora continua, hemos identificado la necesidad de establecer una reunión sincrónica de forma regular para mantenernos alineados y abordar cualquier desafío de manera oportuna. Por lo tanto, hemos decidido crear la Reunión sincrónica los jueves a las 7pm (o un día antes), con el fin de facilitar la coordinación y la comunicación efectiva entre todos los miembros del equipo. Estamos seguros de que esta práctica nos ayudará a mantenernos en la misma página y a seguir alcanzando nuestros objetivos de manera exitosa.

## Burndown chart del sprint 1

<img width="1021" alt="image" src="https://github.com/santiagoalarc/frontVynils/assets/139934363/896957b5-e57d-4fe3-962b-081d03450243">
<img width="1021" alt="Screenshot 2024-05-12 at 3 18 28 PM" src="https://github.com/santiagoalarc/frontVynils/assets/66458397/ebd71f45-1949-4d3f-99aa-0c7f68da8d73">
<img width="1021" alt="Screenshot 2024-05-12 at 3 17 58 PM" src="https://github.com/santiagoalarc/frontVynils/assets/66458397/759c80ff-ad41-4e05-8fd7-76add6ba54dc">


## Reuniones Sprint 2

* [Retrospectiva Sprint 1](https://youtu.be/GBegSLewbf8)
* [Daily #5 - Mayo 4](https://youtu.be/hYWbrEwW3BM)

## Diseño arquitectónico del sistema 
**Este es el link de los recursos:** 
#### Diagrama de Contexto
![components-CONTEXTO (1)](https://github.com/santiagoalarc/frontVynils/assets/66458397/b1b2b67e-d162-45d0-8e1c-a07c5923b0c2)

#### Diagrama de Asociación
![components-ASOCIACION](https://github.com/santiagoalarc/frontVynils/assets/66458397/2ebf24b2-6bcd-4981-bbca-eaf154284b57)

#### Diagrama de Clases
![components-CLASES](https://github.com/santiagoalarc/frontVynils/assets/66458397/3de97e15-7da7-423f-a99a-8cdfc002b50b)

#### Diagrama de Componentes
![components-COMPONENTES](https://github.com/santiagoalarc/frontVynils/assets/66458397/0a84eb80-5709-4c87-8ebf-80eefefb532a)

#### Diagrama de Paquetes
![components-PAQUETES](https://github.com/santiagoalarc/frontVynils/assets/66458397/51509339-68d4-494b-9f43-ee0954e6e9fc)

#### Modelo de datos
![components-MODELO DATOS](https://github.com/santiagoalarc/frontVynils/assets/66458397/40a5a827-8a64-4193-a0d3-f5bca784694b)

### Microoptimizaciones

En el proyecto de Android, recientemente se realizaron microoptimizaciones que se centraron en mejorar la eficiencia y el rendimiento del código. Estas optimizaciones abarcaron dos áreas principales: la eliminación de recursos no utilizados y la modificación del ciclo de procesamiento de respuestas del servidor.

En primer lugar, se llevó a cabo la revisión de los recursos del proyecto para identificar y eliminar aquellos que no estaban siendo utilizados. Esto incluyó recursos de diseño, imágenes, archivos de código y cualquier otro elemento que no contribuyera activamente al funcionamiento de la aplicación. La eliminación de estos recursos no solo redujo el tamaño total de la aplicación, sino que también mejoró la eficiencia del proceso de compilación y la velocidad de carga. Para la eliminación de las importaciones no implementadas se uso la herramienta del IDE el cual consistía en dar clic derecho en el folder app, y luego seleccionar la opción de optimizar importaciones. 

En segundo lugar, se optimizó el ciclo de procesamiento de respuestas del servidor. Se identificó que la variable ítem, utilizada en un ciclo for para procesar los elementos de la respuesta del servidor, tenía un corto tiempo de vida y estaba ocupando memoria innecesaria. Para abordar este problema, se extrajo la variable ítem del ciclo for y se reemplazó con un único objeto en memoria que cambiaba de valor instantáneamente a medida que se procesaban los elementos de la respuesta. Este enfoque permitió utilizar un solo espacio de memoria de manera más eficiente y acceder a las propiedades del objeto mediante métodos, en lugar de crear múltiples variables con un tiempo de vida corto.

![image](https://github.com/santiagoalarc/frontVynils/assets/139934363/a65fb1d0-2dab-4bca-8e30-fbae979a3a5f)


Estas microoptimizaciones no solo mejoraron el rendimiento general de la aplicación, sino que también sentaron las bases para un código más limpio, eficiente y fácil de mantener en el futuro. La atención a estos detalles a nivel de código ha contribuido significativamente a la experiencia del usuario y al éxito del proyecto en su conjunto.

### Estrategia de pruebas
**Las pruebas estan alojadas en com.example.frontVynils:androidTest/ui**

#### Objetivo

El objetivo principal de la estrategia es integrar pruebas de extremo a extremo y escenarios de validación de datos en las funcionalidades desarrolladas en Vynils. Esto con la finalidad de cubrir la totalidad del producto conforme se van desarrollando nuevas funcionalidades durante cada iteración, para esto se establecen los siguientes objetivos específicos: 

* Detectar posibles vulnerabilidades, como errores (Bugs), que puedan aparecer en el desarrollo de Vynils 
* Alcanzar una cobertura de pruebas de mínimo 80% priorizando las funcionalidades CORE. 
* Detectar defectos e inconsistencias en la parte funcional de Vynils 
* Ejecutar pruebas E2E empleando la herramienta Espresso o en su defecto Kraken. 

#### Aplicación Bajo Prueba

La aplicación bajo pruebas sera el presente repositorio que contiene el FrontEnd de la aplicación Vinilos.

#### Técnicas a usar

Dentro de la planeación realizada en el documento final, se establece que las técnicas de pruebas serán las siguientes:

- E2E
- Generación de datos (La estrategia de generación de datos será **Aleatoria**)


#### Resultados obtenidos (Video)

* [Enlace video ejecución de pruebas](https://youtu.be/4QY9XiR8GOA)

![image](https://github.com/santiagoalarc/frontVynils/assets/139934363/690bcdc6-48fd-40e2-9124-130c28640d62)

* Errores encontrados: [Bug1](https://github.com/santiagoalarc/frontVynils/issues/36)

#### Anexos

- [Documento de estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/j_tibaquira_uniandes_edu_co/EcOju3yxPLtNtbeCTfo0hEgB741C54z4C4yM3oXkslA_4w?e=AXbgbq)
