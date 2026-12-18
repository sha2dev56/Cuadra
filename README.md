# Cuadra

**Horarios del equipo y fichaje con QR, en una sola herramienta.**

Cuadra ayuda a cualquier negocio con turnos (tiendas, hostelería, almacenes, clínicas...) a organizar los horarios de su equipo y a controlar la jornada, sin hojas de cálculo ni mensajes sueltos.

> Proyecto de clase de 2.º de DAM para la asignatura *Sistemas de Gestión Empresarial*, aplicando Odoo a un modelo de negocio. Esta versión es un **prototipo funcional de demostración**.

![Panel del encargado](docs/panel.png)

## El problema

Montar el cuadrante cada semana lleva horas: hay que tener en cuenta la apertura del local, la disponibilidad de cada persona, las ausencias y las horas de cada contrato. Además, el control horario es obligatorio y casi siempre se lleva en papel.

## Qué hace Cuadra

- **Horarios automáticos.** Genera el cuadrante de la semana según el horario de apertura, los puestos, la disponibilidad, las ausencias aprobadas y las horas de cada persona.
- **Siempre con validación humana.** El encargado revisa, corrige y publica. Nada llega al equipo sin su visto bueno.
- **Solicitudes.** El equipo pide días libres, vacaciones o permisos con unos pocos botones. El encargado las aprueba o las rechaza antes de generar el horario.
- **Fichaje con código QR.** Cada tienda muestra un código que cambia cada día; el equipo ficha entrada y salida desde el móvil.
- **Turnos libres.** Si queda un hueco, cualquier persona del equipo puede apuntarse.
- **Vistas del horario.** Lista, cuadrante visual por día, semana o mes, con filtro por puesto (caja, sala, almacén...) y el total de horas de cada día.
- **Panel de control.** Solicitudes pendientes, horarios por publicar, turnos sin cubrir y quién está en turno ahora.
- **Exportación a CSV** del horario.

| Horario | Móvil del empleado |
|---|---|
| ![Horario](docs/horario.png) | ![Móvil](docs/movil.png) |

## Cómo funciona

1. **La empresa** crea sus tiendas e invita a encargados y empleados.
2. **Cada tienda** configura su horario de apertura, sus puestos y su equipo.
3. **El equipo** envía solicitudes y consulta sus turnos.
4. **El encargado** valida las solicitudes, genera el horario, lo revisa y lo publica.
5. **El equipo ficha** con el código QR de la tienda.

Hay tres tipos de cuenta: **Empresa** (gestiona las tiendas), **Encargado** (gestiona una tienda) y **Empleado** (consulta turnos, ficha y envía solicitudes).

## Cómo probarlo

Es una web de un solo archivo, sin instalación.

1. Descarga o clona este repositorio.
2. Abre `index.html` en el navegador (mejor Chrome o Edge).
3. En la pantalla de inicio, elige uno de los accesos de demostración: **Empresa**, **Encargado** o **Empleado**.

Si el navegador no guarda los datos al abrir el archivo directamente, sírvelo en local:

```bash
python3 -m http.server 8000
# y abre http://localhost:8000
```

Los datos de la demo se guardan solo en tu navegador.

## Estado del proyecto

Es un prototipo para demostrar el concepto:

- La generación de horarios usa **reglas** (apertura, disponibilidad, ausencias, horas por contrato). Todavía no incorpora inteligencia artificial.
- No hay servidor ni base de datos: todo funciona en el navegador con datos de ejemplo.

## Hoja de ruta

- Inteligencia artificial que aprenda de las preferencias y de los cambios que hace el encargado.
- Servidor y base de datos reales, con cuentas y permisos.
- Integración con Odoo (CRM, Ventas, Facturación) para gestionar clientes y suscripciones.
- Registro de jornada con informe descargable.
- Aviso a los empleados cuando se publica un horario.

## Modelo de negocio

Suscripción mensual por tienda, más IVA:

| Plan | Equipo | Precio orientativo |
|---|---|---|
| Básico | hasta 10 empleados | 15 €/mes |
| Equipo | hasta 30 empleados | 30 €/mes |
| Empresa | sin límite | 60 €/mes |

Todos incluyen horarios, solicitudes, fichaje con QR y puesta en marcha en persona. Los precios son orientativos.

## Autoría

Creado por **Shaghayegh Asghari** (DAM, Universidad de Diseño, Innovación y Tecnología FP).

¿Te interesa Cuadra para tu negocio o quieres colaborar? Abre un *issue* en este repositorio.
