# Equipo CarChain:

## Miembros y roles:

* **Christian Romarís Caamaño** - CTO
    - Tomará las decisiones tecnológicas: arquitectura de la aplicación, conexiones con otros servicios... orientando los procesos a mejorar el producto final.
* **Jorge Berbel Carballal** - CIO
    - Será el responsable de tomar las decisiones en cuanto a la elección de sistemas TI, tanto software (lenguajes y frameworks que se van a emplear para cada módulo), como hardware (sistemas y conexiones bluetooth, conexion con los vehículos).
* **Manuel Framil de Amorín** - CEO
    - Persona encargada de tomar las decisiones sobre que objetivos y en que priorida se deben abordar. Será el responsable de validar que el sistema cumple con los requisitos establecidos.
* **Ángel Paderne Cózar** - COO
    - Perfil encargado de coordinar los procesos y operaciones de la compañía. Responsable de la arquitectura y 
      de la validación funcional del sistema.

## Especificación del sistema a desarrollar:

El proyecto consiste en el desarrollo de una aplicación móvil en la que se podrá registrar y consultar información histórica sobre vehículos motorizados. Los datos se almacenarán sobre una red blockchain, de forma que se asegure la inviolavidad y persistencia de los mismos.
En la aplicación se podrán dar de altas vehículos y registrar la siguiente información sobre ellos:

*   Compras/Ventas con la información de los propietarios
*   Accidentes que haya tenido el vehículo
*   Alteraciones que se hayan hecho sobre el vehículo
*   Reparaciones llevadas a cabo
*   Mantenimientos

Adicionalmente los usuarios podrán vincular un dispositivo bluetooth que permita mantener información actualizada sobre el kilometraje del vehículo.

Toda la información que se introduce podrá ser acompañada de documentos que aseguren la veracidad de los datos. Todos estos datos podrán ser consultados por cualquier usuario que tenga el número de bastidor del vehículo. 

## Arquitectura de comunicaciones:
La arquitectura de la aplicación se dividirá en servicios, que hemos clasificado en 3 capas:
1. Frontend: En esta capa se encuentran la aplicación Android y la página web. Comenzaremos desarrollando la aplicación móvil.
2. Capa de lógica de negocio: En esta capa se agrupan todos los servicios que implementen lógica de negocio.
3. Backend: Agrupa a los servicios que van a encapsular la conexion con las bases de datos y la red de Etherum.

Los servicios expondrán una API que será accesible mediante HTTP. Estas APIs serán consumidas por otros servicios y por las aplicaciones del frontend.

![comms_arch drawio (1)](https://user-images.githubusercontent.com/43822715/155587420-e6e5467d-bfb6-45ce-a3cb-9a7da4e67242.png)

## Estudio del estado del arte:

Actualmente existe una apliación web llamada carchain (https://thecarchain.com/), que no cuenta con aplicación móvil, basada en la idea de almacenar los datos de vehículos sobre una blockchain para facilitar la veracidad información en la compraventa de coches. La aplicación esta orientada principalmente al mercado clásico. Esta aplicación cuenta con las siguientes funcionalidades:

* Registro de usuarios de tipo privado o empresarial.
* Registro de vehículos como vendedor privado o de concesionario.
  - Permite ingresar todos los datos relevantes del vehículo, así como, la documentación asociada: reparaciones, certificados... En diferentes formatos (.PNG, .PDF, etc).
* Publicación del vehículo para su venta.
* Generación de código QR dinámico. La idea es llevar este código pegado en el vehículo de modo que cualquier persona pueda escanearlo y obtener su información al instante.
* Buscador de compra de vehículo.
  - El coche seleccionado se muestra con todos sus detalles, acompañado de una descripción y con enlace a coches similares.
 
![coche1](https://user-images.githubusercontent.com/92544264/155397290-0b4a977d-430d-422c-870e-ed3abd434c61.PNG)

![coche2](https://user-images.githubusercontent.com/92544264/155397330-cd85b9a4-e958-4c25-9454-8e2a44c52821.PNG)

  - Si escaneamos el código QR se muestra la misma información.

![cocheQR](https://user-images.githubusercontent.com/92544264/155407860-ddceffe2-52c2-4f3e-a69d-c3850b0416cf.jpg)


* Existe la funcionalidad de crear "Eventos" donde exponer varios coches al público en directo.


