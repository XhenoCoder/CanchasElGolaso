# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
<!-- Escriban el mismo nombre que pondrán en el formulario. -->
<!-- Canchas El golazo -->

## Integrantes
<!-- Una persona por línea: nombre — código del pasaporte del evento. Máximo cuatro personas. -->
<!-- Nicolas Gutierrez Ramirez, Santiago Rivera Hernandez, Daniel Castaneda londono, Miguel Angel Rueda Colonia -->

## App en PartyRock
<!-- Peguen la URL pública que copiaron al compartir la app. -->
<!-- https://partyrock.aws/u/DanielCL/4-cXInhhp0Qe/Gestion-de-Reservas-de-Canchas -->

## Problema
<!-- Expliquen qué pasa, a quién le pasa y qué le ayudaría a resolverlo. -->
<!-- ¿Qué pasa?

Los negocios de alquiler de canchas de fútbol suelen gestionar sus reservas de forma manual: por WhatsApp, llamadas telefónicas o cuadernos físicos. Esto genera errores frecuentes como reservas duplicadas (dos clientes reservando la misma cancha en el mismo horario), falta de registro claro de quién reservó qué y cuándo, y confusión sobre cuántos jugadores se necesitan según el tipo de cancha (fútbol 5, 7 u 11).

¿A quién le pasa?

Le ocurre principalmente a dueños y administradores de negocios locales de alquiler de canchas de fútbol, que no cuentan con un sistema digital organizado y dependen de procesos informales para coordinar sus reservas diarias. También afecta a los clientes, quienes a veces llegan a una cancha ya ocupada por un error de coordinación, o reservan sin cumplir con el número mínimo de jugadores necesario para ese tipo de cancha.

¿A quién le ayudaría a resolverlo?

Esta Flow, Canchas El Golazo, ayuda directamente al negocio de alquiler de canchas, dándole una herramienta simple para capturar cada reserva con todos los datos necesarios (cliente, cédula, cancha, fecha, hora, duración y jugadores), validar automáticamente inconsistencias (cruces de horario, antelación mínima, número insuficiente de jugadores) y generar tanto un comprobante atractivo para el cliente como un registro interno ordenado para el negocio. En consecuencia, también beneficia al cliente final, que recibe una confirmación clara y confiable de su reserva, evitando malentendidos o conflictos de horario.
 -->

## Cómo funciona
<!-- Cuenten qué ingresa la persona, qué hace la IA y qué resultado recibe. -->
<!-- El cliente ingresa a la Flow y encuentra un formulario simple de reserva. Primero completa sus datos personales: nombre completo y número de cédula. Luego selecciona la cancha que desea alquilar entre las tres opciones disponibles (Cancha 1 - Fútbol 5, Cancha 2 - Fútbol 7, Cancha 3 - Fútbol 11), indica la fecha y hora en que quiere jugar, elige la duración del alquiler (mínimo 1 hora) y escribe el número de jugadores que participarán. Opcionalmente, puede agregar notas adicionales como requerimientos especiales.

Antes de confirmar nada, la Flow valida automáticamente la información ingresada: revisa que la fecha sea coherente, recuerda que debe reservarse con al menos 2 horas de antelación, verifica que la cancha elegida esté libre comparando con los horarios que el negocio ya tiene registrados como ocupados, y confirma que el número de jugadores cumpla el mínimo requerido según el tipo de cancha (10 para fútbol 5, 14 para fútbol 7, 22 para fútbol 11).

Si todo está en orden, la Flow genera dos resultados al mismo tiempo: un comprobante de reserva vistoso y amigable para el cliente, con todos los datos de su reserva confirmada, y un registro interno en formato de tabla para que el negocio lleve su propio historial organizado de reservas.

Si en cambio se detecta algún problema (por ejemplo, un cruce de horario o jugadores insuficientes), la Flow no genera el comprobante ni el registro. En su lugar, muestra un recuadro especial de errores de reserva, con una lista clara y numerada de cada inconsistencia encontrada junto con una sugerencia para solucionarla, como cambiar de horario, aumentar jugadores o elegir otra cancha. -->

## Prompts
<!-- Copien exactamente las instrucciones de los widgets de IA e indiquen el nombre de cada widget. -->
<!-- Crear una aplicacion para la gestion de un negocio de alquiler de canchas de futbol, el negocio basicamente necesita una aplicacion para optimizar el tema de alquilar canchas de futbol a sus clientes, llevando un registro primero de los usuarios y cada usuario la hora, fecha y cancha que alquilo

Vale mira, las variables que se le van a pedir al usuario para reservar exitosamente la cancha son: El nombre de quien lo reserva, la cancha que se reserva, la cedula de la persona que reserva, la fecha, la hora, el numero de personas que van a jugar. Ademas ajustalo para que se vea visualmente mas bonito y llamativo. El nombre dejalo como "Canchas el golazo"

Bueno mira, vamos a ajustar pequeños detalles, el primero seria que al usuario entrar y ver las canchas, solo lle aparezcan las canchas disponibles para que por ejemplo dos personas no vayan a reservar la misma cancha en los mismos horarios. Segundo que la cancha se tenga que registrar con minimo 1 hora de alquiler. Tercero que la fecha sea futura, que no se puedan fechas pasadas y reservar la cancha con minimo 2 horas de antelacion   
Bien, ahora necesito que coincida el tema de los numeros de jugadores, si es futbol 5 necesita minimo 10 jugadores, si es futbol 7, necesita minimo 14 jugadores, creo que ya me entiendes como funciona. Ahora necesito que cuando haya inconsistencias a la hora de reservar los muestres en otro recuadro, no en el de comprobante de reserva ni en el registro interno, tipo que haya otro recuadro para cuando haya errores y que se vean bien bonitos enumerados.

Ahora, para ya ir finalizando, quiero que el comprobante de reserva y el registro interno se vean bien visualmente, que se vean llamativos. Que los Errores de reserva se vean en color rojo si hay errores, que el recuadro se vea de color rojo.

-->




## Cómo probarla
<!-- Escriban los pasos, incluyan una entrada que se pueda copiar y describan qué debería salir. -->
<!-- Canchas El Golazo:


Para probar la Flow, simplemente completa los campos del formulario como si fueras un cliente real haciendo una reserva. Ingresa un nombre y una cédula de prueba, selecciona una cancha (por ejemplo, Cancha 1 - Fútbol 5), elige una fecha futura y una hora que cumpla con al menos 2 horas de antelación respecto al momento actual, selecciona la duración del alquiler, y escribe un número de jugadores acorde al tipo de cancha elegida (mínimo 10 para fútbol 5, 14 para fútbol 7, 22 para fútbol 11). Puedes dejar las notas adicionales en blanco o agregar algo como "llevan balón propio".

Para ver el funcionamiento completo, te recomiendo probar dos escenarios:

Escenario exitoso: completa todos los datos correctamente, cumpliendo fecha futura, antelación mínima, duración de al menos 1 hora y número de jugadores suficiente. Si quieres simular disponibilidad, puedes dejar vacío o escribir algo distinto en el campo "Horarios Ya Ocupados". Deberías ver aparecer el Comprobante de Reserva y el Registro Interno con el diseño llamativo y los datos confirmados.

Escenario con errores: intenta reservar con menos jugadores de los requeridos para la cancha elegida, o escribe en "Horarios Ya Ocupados" un horario que coincida exactamente con la cancha, fecha y hora que estás reservando, para simular un cruce. En este caso, el recuadro de Comprobante y Registro Interno mostrarán un mensaje breve de rechazo, y el recuadro de Errores de Reserva mostrará la alerta visual con la lista numerada de inconsistencias encontradas y sus sugerencias de corrección.

Así puedes confirmar que tanto el flujo exitoso como el de validación de errores funcionan correctamente-->

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
<!-- LLENAR -->

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
<!-- LLENAR -->
