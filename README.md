# Spring IoC para .NET

➡️ Curso relacionado: **[Spring IoC para .NET](https://stahe.github.io/es-springioc-dotnet-avril-2005/)**

Este documento presenta los principios de **la inversión de control (IoC – Inversion of Control)** y su implementación en el ecosistema **.NET** gracias al framework **Spring.NET**, una adaptación del framework **Spring** diseñado inicialmente para Java. 

El objetivo es mostrar cómo mejorar el diseño de aplicaciones **desacoplando los componentes** y delegando su ensamblaje a un contenedor de configuración.

---

# Objetivos del documento

Este tutorial tiene como objetivos:

- descubrir las posibilidades de **configuración e integración del framework Spring** en una aplicación .NET  
- comprender el concepto de **Inversión de control (IoC)**  
- aprender a utilizar la **inyección de dependencias (Dependency Injection)** para desacoplar los componentes  
- poner en práctica estos conceptos en **ejemplos concretos en VB.NET** 

---

# Contexto

Las ideas presentadas en este documento se inspiran en gran medida en el libro de **Rod Johnson**:

**J2EE Development without EJB (Wrox, 2004)**

Este libro sentó las bases de la filosofía de Spring: construir aplicaciones más sencillas, más modulares y más fáciles de probar, evitando las pesadas dependencias de los frameworks tradicionales.

Ya existe un documento similar para **Spring / Java**.  
El presente tutorial retoma los mismos conceptos y los **adapta a la plataforma .NET**. 

---

# Spring.NET

En el momento de redactar este documento:

- **Spring.NET** se encuentra en la versión **0.6 RC3 (abril de 2005)**  
- solo se han portado algunas funcionalidades del Spring Java original  
- sin embargo, las funcionalidades esenciales están disponibles:

- **Inversión de control (IoC)**
- **Programación orientada a aspectos (AOP)**

Este tutorial se centra principalmente en **la IoC**, que constituye el núcleo de la filosofía de Spring. 

---

# Principio: Inversión de control (IoC)

En una arquitectura clásica, un objeto:

- crea él mismo sus dependencias;
- controla directamente los objetos que necesita

Con **IoC**:

- las dependencias son **inyectadas por un contenedor**
- los componentes se vuelven **débilmente acoplados**
- la configuración se **externaliza**

Esto permite:

- una **mejor mantenibilidad**
- una **mayor capacidad de prueba**
- una **arquitectura más flexible**

---

# Ejemplos prácticos

La parte práctica del documento contiene varios ejemplos que ilustran:

- la configuración de componentes Spring.NET
- la inyección de dependencias
- la implementación de objetos de negocio desacoplados

Los ejemplos están escritos en **VB.NET**.

Las pruebas utilizan el marco **NUnit**, equivalente en .NET del marco **JUnit** utilizado en el ecosistema Java. 

---

# Requisitos previos

Para seguir los ejemplos:

- entorno **.NET**
- **Spring.NET**
- **NUnit** para la ejecución de pruebas unitarias

Los anexos del documento explican:

- dónde descargar estas herramientas
- cómo instalarlas

---

# Filosofía de Spring

El principal interés de Spring no reside únicamente en sus mecanismos técnicos, sino sobre todo en su **filosofía de diseño**:

- separación de responsabilidades  
- bajo acoplamiento entre componentes  
- configuración externa de las dependencias  
- arquitectura orientada a pruebas

Estos principios permiten diseñar aplicaciones **más sencillas, más modulares y más robustas**.

