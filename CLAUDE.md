# CLAUDE.md

Contexto del proyecto **Yume** para Claude Code.

## Cómo quiero trabajar

- **Idioma:** háblame siempre en español y explícame el porqué de cada cambio. Estoy aprendiendo.
- **Ladrillo a ladrillo:** un paso pequeño cada vez. Tiene que compilar y funcionar antes de seguir.
- **Escribo yo el código, con tu guía.** Antes de crear o modificar archivos, explícame qué vas a hacer y espera a que te diga que sí.
- **Varias opciones:** si algo se puede hacer de varias formas, dime cuál es la más habitual hoy en Android y por qué.
- **Nombres en español** para clases, variables y funciones, como en RepairMe (por ejemplo `Pedido`, `Usuario`, `validarCorreoPassword`).
- **Commits:** al terminar cada paso, recuérdame hacer commit con un mensaje claro en español.

## Proyecto

Yume (夢, "sueño" en japonés) es una app Android de pedidos para una tienda de manga. Es mi proyecto personal de portfolio, hecho por mí para aprender MVVM y Retrofit.

Se inspira en **RepairMe**, mi proyecto de fin de ciclo DAM (app de un taller de reparaciones con Firebase), y reutilizará partes de él adaptadas.

## Stack

- **Kotlin + Jetpack Compose** (Material 3).
- **Arquitectura MVVM:**
  - Cada pantalla tiene su ViewModel; los datos viven en repositorios.
  - La pantalla solo pinta el estado y avisa de lo que hace el usuario.
  - El ViewModel decide.
  - El repositorio habla con Firebase o con la API.
- **Firebase:**
  - Authentication (email y Google).
  - Realtime Database para usuarios y pedidos.
- **Retrofit** con la API de Jikan (`https://api.jikan.moe/v4`, gratuita y sin clave) para buscar mangas y obtener título, autor y portada.
- **Generación de PDFs** (tickets y facturas), adaptando la de RepairMe.

## Funcionalidades

- **Roles:**
  - Administrador: gestiona catálogo, precios y stock.
  - Dependiente: prepara pedidos.
  - Cliente: compra y sigue su pedido.
- **Catálogo:** el administrador busca un manga en Jikan y lo añade al stock con su precio.
- **Carrito:** compartido entre catálogo, detalle y carrito, gestionado con un ViewModel compartido.
- **Estados del pedido:** pendiente → en preparación → listo para recoger → entregado.
- **Más adelante:** tests unitarios de los ViewModels.

## Estructura de paquetes

```
data/
  model/
  remote/
  repository/
ui/
  screens/<pantalla>/   → <Pantalla>Screen + <Pantalla>ViewModel
  theme/
utils/
```

## Pendiente

- [x] Cambiar el paquete de `com.example.yume` a `com.carla.yume` (incluidos `namespace` y `applicationId`) **antes de conectar Firebase**.
