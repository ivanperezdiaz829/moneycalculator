# **MoneyCalculator**
## Calculadora de conversión de divisas con tipos de cambio en tiempo real

![Java](https://img.shields.io/badge/Java-17-orange?logo=java&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-Desktop%20UI-blue)
![Maven](https://img.shields.io/badge/Maven-Build%20Tool-red?logo=apachemaven&logoColor=white)
![Arquitectura](https://img.shields.io/badge/Arquitectura-Clean%20MVC-purple)
![Status](https://img.shields.io/badge/Status-Completado-success)

---

## ¿En qué consiste?

**MoneyCalculator** es una aplicación de escritorio desarrollada en **Java** que permite al usuario **convertir una cantidad de dinero entre distintas divisas**. Las divisas disponibles y los tipos de cambio se cargan dinámicamente desde un **WebService**, garantizando datos actualizados y una clara separación entre lógica de negocio e infraestructura.

El proyecto está diseñado con un fuerte enfoque en **Clean Code**, aplicando patrones como **Command** y **MVC**, y separando completamente la interfaz gráfica del dominio y de las fuentes de datos.

### Características Principales

* **Arquitectura limpia:** Separación total entre UI, dominio y fuentes de datos.
* **Datos en tiempo real:** Los tipos de cambio se obtienen dinámicamente desde un WebService.
* **Extensible:** Sustitución sencilla de la UI, el origen de los datos o los servicios externos sin tocar el dominio.
* **Testeable:** Implementaciones `mock` incluidas para pruebas y desarrollo sin dependencia de servicios externos.
* **Interfaz intuitiva:** UI desarrollada con Swing, clara y funcional.

---

## Stack Tecnológico

El proyecto ha sido desarrollado en **Java** utilizando las siguientes tecnologías:

* **Java + Swing:** Lógica de negocio e interfaz gráfica de escritorio.
* **Maven:** Gestión de dependencias y construcción del proyecto.
* **WebService:** Fuente de datos externa para divisas y tipos de cambio actualizados.
* **Command Pattern:** Desacoplamiento entre la UI y la lógica de conversión.
* **MVC:** Organización clara de responsabilidades entre modelo, vista y controlador.

---

## Arquitectura

La aplicación se organiza en dos capas bien definidas:

| Capa | Descripción |
| :--- | :--- |
| **application** | Implementaciones concretas: UI Swing, WebService y Mocks |
| **architecture** | Núcleo del sistema, completamente independiente de frameworks |

### Principios, técnicas y patrones aplicados

| Patrón / Principio | Uso en el proyecto |
| :--- | :--- |
| **Clean Code** | Nomenclatura, cohesión y legibilidad en todo el código |
| **Command Pattern** | Desacopla el botón "Calcular" de la lógica de conversión |
| **MVC** | Separa modelo, interfaz y control de flujo |
| **SRP** | Cada clase tiene una única responsabilidad bien definida |

---

## Estructura del proyecto

```
software.ulpgc.moneycalculator
│
├── application
│   ├── mock
│   │   ├── Main
│   │   ├── MockCurrencyLoader
│   │   └── MockExchangeMoneyRate
│   │
│   └── sabina
│       ├── Desktop
│       ├── Main
│       └── WebService
│
├── architecture
│   ├── control
│   │   ├── Command
│   │   └── ExchangeCommand
│   │
│   ├── io
│   │   ├── CurrencyLoader
│   │   └── ExchangeRateLoader
│   │
│   ├── model
│   │   ├── Currency
│   │   ├── ExchangeRate
│   │   └── Money
│   │
│   └── ui
│       ├── CurrencyDialog
│       ├── MoneyDialog
│       └── MoneyDisplay
```

---

## Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/ivanperezdiaz829/moneycalculator
   cd moneycalculator
   ```

2. **Compilar con Maven:**
   ```bash
   mvn clean install
   ```

3. **Ejecutar en modo prueba (Mock):**
   ```bash
   # Ejecutar la clase application.mock.Main
   # Se utilizarán datos simulados, sin necesidad de conexión
   ```

4. **Ejecutar en modo producción (WebService):**
   ```bash
   # Ejecutar la clase application.sabina.Main
   # La aplicación cargará divisas y tipos de cambio desde el servicio web
   ```

---

## Autoría

Este proyecto ha sido desarrollado como parte de una práctica de Ingeniería del Software 2 con arquitectura limpia por:

* **Iván Pérez Díaz** -  [GitHub](https://github.com/ivanperezdiaz829)

---

*Este software es un proyecto académico orientado a la práctica de patrones de diseño y arquitectura limpia en Java.*