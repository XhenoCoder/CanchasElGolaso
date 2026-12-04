# 🏟️ Canchas El Golazo · Ficha del Build con IA

> Flow para gestionar las reservas de canchas de fútbol de forma rápida, clara y sin errores de coordinación.

---

## 👥 Equipo

**Canchas El Golazo**

## 🧑‍🤝‍🧑 Integrantes

| # | Nombre | Código de pasaporte |
|:-:|--------|---------------------|
| 1 | Nicolas Gutierrez Ramirez | _Pendiente_ |
| 2 | Santiago Rivera Hernandez | _Pendiente_ |
| 3 | Daniel Castaneda londono | _Pendiente_ |
| 4 | Miguel Angel Rueda Colonia | _Pendiente_ |

## 🚀 App en PartyRock

🔗 [Abrir la app](https://partyrock.aws/u/DanielCL/4-cXInhhp0Qe/Gestion-de-Reservas-de-Canchas)

---

## ❗ Problema

**¿Qué pasa?**

Los negocios de alquiler de canchas de fútbol suelen gestionar sus reservas de forma manual: por WhatsApp, llamadas telefónicas o cuadernos físicos. Esto genera errores frecuentes como reservas duplicadas (dos clientes reservando la misma cancha en el mismo horario), falta de registro claro de quién reservó qué y cuándo, y confusión sobre cuántos jugadores se necesitan según el tipo de cancha (fútbol 5, 7 u 11).

**¿A quién le pasa?**

Le ocurre principalmente a dueños y administradores de negocios locales de alquiler de canchas de fútbol, que no cuentan con un sistema digital organizado y dependen de procesos informales para coordinar sus reservas diarias. También afecta a los clientes, quienes a veces llegan a una cancha ya ocupada por un error de coordinación, o reservan sin cumplir con el número mínimo de jugadores necesario para ese tipo de cancha.

**¿A quién le ayudaría a resolverlo?**

Esta Flow, Canchas El Golazo, ayuda directamente al negocio de alquiler de canchas, dándole una herramienta simple para capturar cada reserva con todos los datos necesarios (cliente, cédula, cancha, fecha, hora, duración y jugadores), validar automáticamente inconsistencias (cruces de horario, antelación mínima, número insuficiente de jugadores) y generar tanto un comprobante atractivo para el cliente como un registro interno ordenado para el negocio. En consecuencia, también beneficia al cliente final, que recibe una confirmación clara y confiable de su reserva, evitando malentendidos o conflictos de horario.

---

## ⚙️ Cómo funciona

### 1️⃣ Ingreso de datos
El cliente ingresa a la Flow y encuentra un formulario simple de reserva:

- 🪪 **Datos personales:** nombre completo y número de cédula.
- 🏟️ **Cancha:** una de las tres opciones disponibles (ver tabla abajo).
- 📅 **Fecha y hora** en que quiere jugar.
- ⏱️ **Duración** del alquiler (mínimo 1 hora).
- 👟 **Número de jugadores** que participarán.
- 📝 **Notas** adicionales (opcional), por ejemplo requerimientos especiales.

| Cancha | Tipo | Jugadores mínimos |
|--------|------|:-----------------:|
| Cancha 1 | Fútbol 5 | 10 |
| Cancha 2 | Fútbol 7 | 14 |
| Cancha 3 | Fútbol 11 | 22 |

### 2️⃣ Validación automática
Antes de confirmar nada, la Flow revisa:

- ✅ Que la fecha sea coherente.
- ⏰ Que la reserva tenga al menos **2 horas de antelación**.
- 🔍 Que la cancha esté libre, comparando con los horarios ya registrados como ocupados.
- 👥 Que el número de jugadores cumpla el mínimo de su tipo de cancha.

### 3️⃣ Resultado

| Si todo está bien ✅ | Si hay un problema ❌ |
|----------------------|------------------------|
| Se genera un **comprobante de reserva** llamativo para el cliente. | No se genera comprobante ni registro. |
| Se genera un **registro interno** en tabla para el historial del negocio. | Aparece un **recuadro rojo de errores** con una lista numerada de inconsistencias. |
| | Cada error incluye una **sugerencia** para solucionarlo: cambiar de horario, aumentar jugadores o elegir otra cancha. |

---

## 🧠 Prompts

> 📌 **Widget:** _[nombre pendiente]_

### Prompt 1 · Creación de la app
> Crear una aplicacion para la gestion de un negocio de alquiler de canchas de futbol, el negocio basicamente necesita una aplicacion para optimizar el tema de alquilar canchas de futbol a sus clientes, llevando un registro primero de los usuarios y cada usuario la hora, fecha y cancha que alquilo

### Prompt 2 · Variables y estilo
> Vale mira, las variables que se le van a pedir al usuario para reservar exitosamente la cancha son: El nombre de quien lo reserva, la cancha que se reserva, la cedula de la persona que reserva, la fecha, la hora, el numero de personas que van a jugar. Ademas ajustalo para que se vea visualmente mas bonito y llamativo. El nombre dejalo como "Canchas el golazo"

### Prompt 3 · Disponibilidad y reglas de tiempo
> Bueno mira, vamos a ajustar pequeños detalles, el primero seria que al usuario entrar y ver las canchas, solo lle aparezcan las canchas disponibles para que por ejemplo dos personas no vayan a reservar la misma cancha en los mismos horarios. Segundo que la cancha se tenga que registrar con minimo 1 hora de alquiler. Tercero que la fecha sea futura, que no se puedan fechas pasadas y reservar la cancha con minimo 2 horas de antelacion

### Prompt 4 · Número de jugadores
> Bien, ahora necesito que coincida el tema de los numeros de jugadores, si es futbol 5 necesita minimo 10 jugadores, si es futbol 7, necesita minimo 14 jugadores, creo que ya me entiendes como funciona. Ahora necesito que cuando haya inconsistencias a la hora de reservar los muestres en otro recuadro, no en el de comprobante de reserva ni en el registro interno, tipo que haya otro recuadro para cuando haya errores y que se vean bien bonitos enumerados.

### Prompt 5 · Diseño final
> Ahora, para ya ir finalizando, quiero que el comprobante de reserva y el registro interno se vean bien visualmente, que se vean llamativos. Que los Errores de reserva se vean en color rojo si hay errores, que el recuadro se vea de color rojo.

---

## 🧪 Cómo probarla

### Paso a paso
1. Completa el formulario como si fueras un cliente real.
2. Ingresa un **nombre** y una **cédula** de prueba.
3. Selecciona una cancha, por ejemplo **Cancha 1 - Fútbol 5**.
4. Elige una **fecha futura** y una **hora** con al menos 2 horas de antelación.
5. Selecciona la **duración** (mínimo 1 hora).
6. Escribe un número de jugadores acorde al tipo de cancha.
7. Opcional: en notas escribe algo como `llevan balón propio`.

### 🟢 Escenario exitoso
- Completa todos los datos correctamente (fecha futura, antelación mínima, duración de al menos 1 hora y jugadores suficientes).
- Si quieres simular disponibilidad, deja vacío el campo **"Horarios Ya Ocupados"** o escribe algo distinto.
- **Resultado esperado:** aparecen el **Comprobante de Reserva** y el **Registro Interno** con los datos confirmados.

### 🔴 Escenario con errores
- Opción A: reserva con menos jugadores de los requeridos para la cancha elegida.
- Opción B: en **"Horarios Ya Ocupados"** escribe un horario que coincida exactamente con la cancha, fecha y hora que estás reservando.
- **Resultado esperado:** el Comprobante y el Registro Interno muestran un mensaje breve de rechazo, y el recuadro de **Errores de Reserva** muestra la alerta roja con la lista numerada de inconsistencias y sus sugerencias.

---


## 📸 Capturas

![Captura de la app 1](<Capturas/WhatsApp Image 2026-12-04 at 16.54.49.jpeg>)

![Captura de la app 2](<Capturas/WhatsApp Image 2026-12-04 at 17.03.53.jpeg>)

![Captura de la app 3](<Capturas/WhatsApp Image 2026-12-04 at 17.17.26.jpeg>)


## 🔭 Siguientes pasos

Una vez que hayas probado la Flow y confirmes que funciona como esperas, el siguiente paso es publicarla para poder compartirla con tu equipo o clientes. Mientras esté en modo privado, solo tú puedes verla y usarla; al publicarla, podrás generar un enlace para compartirla con otras personas que tengan cuenta en PartyRock.

También vale la pena considerar algunas mejoras a futuro, dependiendo de cómo evolucione el negocio. Por ejemplo, se podría ampliar el campo de "Horarios Ya Ocupados" para que el negocio lo actualice fácilmente antes de cada jornada, agregar precios por cancha y horario para que el comprobante incluya el costo total del alquiler, o incorporar un recordatorio de pago o política de cancelación en el mensaje de confirmación.

> ⚠️ **Limitación actual:** dado que PartyRock no tiene conexión a bases de datos ni verifica la hora real del sistema, la validación de disponibilidad y de fecha/hora depende de que el negocio actualice manualmente el campo de horarios ocupados y de que el cliente ingrese fecha y hora correctas. Si el negocio crece y necesita una validación 100% automática y en tiempo real contra una base de datos, el siguiente paso natural sería migrar esta lógica a una aplicación con backend propio.

Por ahora, te recomiendo usar esta Flow tal como está para organizar las reservas de forma mucho más clara y visual que antes, e ir ajustándola con pequeños cambios según la retroalimentación que recibas al usarla en el día a día del negocio.
