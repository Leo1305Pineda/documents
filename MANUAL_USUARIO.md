# Manual de Usuario - Flight Epic

Este documento explica de forma sencilla qué hace cada uno de los dos sistemas que componen Flight Epic: el **Backend** y el **Portal Web**. Está escrito para que cualquier persona, sin conocimientos técnicos, pueda entender el alcance y la utilidad de cada uno.

---

## 1. ¿Qué es Flight Epic?

Flight Epic es una plataforma de reservas de viajes en línea que permite a las personas buscar, comparar y reservar vuelos, hoteles y paquetes turísticos (vuelo + hotel) principalmente en Venezuela y destinos internacionales.

El sistema está dividido en dos partes que trabajan juntas:

1. **Backend** - El "cerebro" del sistema. Es donde se procesan las búsquedas, se conectan con aerolíneas y hoteles, se gestionan los pagos y se guarda toda la información.
2. **Portal Web (portal-next)** - La "cara" del sistema. Es la página web que ven los clientes para buscar y reservar sus viajes.

---

## 2. Backend - El sistema de gestión interna

El backend es una aplicación potente que funciona detrás de escena. Incluye un **panel administrativo** al que solo pueden acceder los empleados de Flight Epic (no los clientes comunes).

### ¿Para qué sirve el panel administrativo?

El panel administrativo permite a los empleados de Flight Epic gestionar todo el negocio desde un solo lugar. Se accede a través de una dirección web especial (por ejemplo: `http://localhost/admin/login`).

### Funcionalidades principales del panel administrativo

#### A. Gestión de Vuelos
- **Buscar vuelos:** Permite buscar disponibilidad de vuelos en diferentes aerolíneas.
- **Ver reservas:** Muestra todas las reservas de vuelos hechas por los clientes.
- **Gestionar estados:** Permite ver si una reserva está pendiente, confirmada, pagada o cancelada.
- **Frecuencias de vuelo:** Configura qué días de la semana vuela cada aerolínea entre dos ciudades.

#### B. Gestión de Hoteles
- **Buscar hoteles:** Permite buscar hoteles disponibles en diferentes destinos.
- **Ver detalles:** Muestra información de cada hotel, incluyendo fotos, comodidades y reseñas de TripAdvisor.
- **Gestionar reservas:** Muestra todas las reservas de habitaciones de hotel.
- **Configurar habitaciones:** Define los tipos de habitación, precios y disponibilidad.

#### C. Paquetes Turísticos
- **Crear paquetes:** Arma ofertas que incluyen vuelo + hotel juntos (por ejemplo: "Margarita 3 días 2 noches").
- **Ver paquetes disponibles:** Lista todos los paquetes que se pueden vender.
- **Gestionar disponibilidad:** Activa o desactiva paquetes según la temporada.

#### D. Clientes y Usuarios
- **Clientes:** Lista todas las personas que han hecho reservas en el sistema.
- **Usuarios del sistema:** Gestiona los empleados que tienen acceso al panel administrativo.
- **Agentes:** Gestiona los agentes de viajes que atienden a los clientes.

#### E. Pagos y Finanzas
- **Pagos con tarjeta:** Procesa pagos mediante Stripe (tarjetas de crédito y débito).
- **Billetera digital:** Gestiona los saldos y pagos de los clientes.
- **Transferencias bancarias:** Registra pagos hechos por transferencia.
- **Reportes de ventas:** Genera reportes de cuánto se ha vendido en un período.

#### F. Ofertas y Descuentos
- **Cupones:** Crea códigos de descuento que los clientes pueden usar al reservar.
- **Ofertas especiales:** Publica promociones en la página web.

#### G. Información de Destinos
- **Países y ciudades:** Gestiona la lista de destinos disponibles.
- **Aeropuertos:** Registra los aeropuertos desde los cuales se puede volar.
- **Aerolíneas:** Gestiona las aerolíneas con las que Flight Epic trabaja.

#### H. Soporte al Cliente
- **Preguntas frecuentes (FAQ):** Crea y edita las preguntas y respuestas que aparecen en la web.
- **Formulario de contacto:** Recibe los mensajes que los clientes envían desde la web.
- **Notificaciones:** Envía correos electrónicos a los clientes sobre sus reservas.

### Aerolíneas con las que se conecta el backend

El sistema puede buscar vuelos en varias aerolíneas y proveedores:

1. **KIU** - Busca vuelos en múltiples aerolíneas a través de un proveedor tecnológico.
2. **Conviasa** - Aerolínea venezolana de bandera.
3. **Avior** - Aerolínea venezolana.
4. **Venezolana** - Aerolínea venezolana.
5. **Duffel** - Proveedor internacional de vuelos.
6. **Grupo CTG** - Proveedor de viajes y turismo.
7. **BT Travel** - Proveedor de vuelos y hoteles.

---

## 3. Portal Web - La página para clientes

El portal web es la página que ven los clientes cuando visitan Flight Epic. Está diseñada para ser fácil de usar, atractiva y funcionar bien en computadoras y teléfonos celulares.

### Página de inicio

Cuando un cliente entra a la página principal, ve:

- **Banner principal:** Imagen atractiva con información sobre viajes.
- **Ofertas de paquetes:** Tarjetas con paquetes turísticos disponibles (por ejemplo: "Margarita 3 días 2 noches", "Los Roques 3 días 2 noches").
- **Lista de aerolíneas:** Muestra con qué aerolíneas se puede volar.
- **Artículos del blog:** Información útil sobre viajes.

### Búsqueda de vuelos

El cliente puede buscar vuelos siguiendo estos pasos:

1. **Selecciona el origen:** De qué ciudad sale (por ejemplo: Caracas).
2. **Selecciona el destino:** A qué ciudad va (por ejemplo: Margarita).
3. **Selecciona las fechas:** Fecha de ida y, opcionalmente, fecha de regreso.
4. **Selecciona los pasajeros:** Cuántos adultos, niños y bebés viajarán.
5. **Busca:** El sistema busca vuelos disponibles y muestra los resultados.

Mientras busca, el cliente ve una barra de progreso que le indica en qué está el sistema (buscando, procesando, mostrando resultados).

### Resultados de vuelos

Después de buscar, el cliente ve una lista de vuelos disponibles con:

- Nombre de la aerolínea
- Precio total
- Hora de salida y llegada
- Duración del vuelo
- Si es viaje de ida o ida y vuelta

### Reserva de vuelos

Cuando el cliente elige un vuelo, pasa por un proceso de reserva en 3 pasos:

1. **Información del cliente:** Nombre, apellido, teléfono, correo electrónico, tipo y número de documento de identidad, dirección.
2. **Información de pasajeros:** Datos de cada persona que viajará.
3. **Información de pago:** Selecciona cómo pagará (tarjeta de crédito, transferencia, etc.).

Al finalizar, el cliente recibe un mensaje confirmando que su reserva fue creada y que será contactado para completar el pago.

### Búsqueda de hoteles

El cliente puede buscar hoteles de forma similar a los vuelos:

1. **Selecciona el destino:** A qué ciudad va.
2. **Selecciona las fechas:** Fecha de entrada y salida del hotel.
3. **Selecciona los huéspedes:** Cuántos adultos y niños se hospedarán.
4. **Busca:** El sistema muestra hoteles disponibles.

### Detalles del hotel

Al hacer clic en un hotel, el cliente ve:

- Fotos del hotel (provenientes de TripAdvisor)
- Descripción y comodidades
- Reseñas y calificaciones de otros viajeros
- Precio por noche según las fechas seleccionadas

### Reserva de hotel

El proceso de reserva de hotel tiene 2 pasos:

1. **Información del cliente:** Los mismos datos que para vuelos.
2. **Información de pago:** Cómo pagará la estadía.

### Paquetes turísticos

En la sección de paquetes, el cliente puede ver ofertas que incluyen vuelo y hotel juntos. Puede filtrar por ciudad de origen y ver detalles de cada paquete.

### Páginas informativas

El portal incluye páginas con información útil:

- **Nosotros (About Us):** Información sobre Flight Epic.
- **Preguntas frecuentes (FAQ):** Respuestas a dudas comunes de los clientes.
- **Términos y Condiciones:** Reglas de uso del servicio.
- **Política de Privacidad:** Cómo se protege la información personal de los clientes.

### Otras funciones

- **Botón de WhatsApp:** Los clientes pueden escribir directamente por WhatsApp para hacer consultas.
- **Diseño responsivo:** La página se ve bien tanto en computadoras como en teléfonos celulares.

---

## 4. ¿Cómo trabajan juntos el Backend y el Portal?

Imagina que el sistema es como un restaurante:

- **El Portal Web es el salón donde los clientes están sentados.** Es bonito, cómodo y fácil de usar. Los clientes miran el menú (vuelos, hoteles, paquetes) y hacen sus pedidos.
- **El Backend es la cocina.** Es donde se prepara todo: se reciben los pedidos, se buscan los ingredientes (vuelos disponibles, habitaciones de hotel), se procesan los pagos y se organiza todo para que el cliente reciba lo que pidió.

Cuando un cliente busca un vuelo en el portal:
1. El portal envía la solicitud al backend.
2. El backend consulta a las aerolíneas (KIU, Conviasa, Avior, etc.) para ver qué vuelos hay disponibles.
3. El backend envía los resultados de vuelta al portal.
4. El portal muestra los vuelos al cliente.

Cuando el cliente reserva y paga:
1. El portal envía los datos del cliente y el pago al backend.
2. El backend procesa el pago con Stripe o registra la transferencia.
3. El backend guarda la reserva en su base de datos.
4. El portal le muestra al cliente un mensaje de éxito.

---

## 5. Resumen de alcance

| Área | Backend (Panel Administrativo) | Portal Web (Para Clientes) |
|------|-------------------------------|---------------------------|
| ¿Quién lo usa? | Empleados de Flight Epic | Clientes generales |
| ¿Qué se puede hacer? | Gestionar todo el negocio | Buscar y reservar viajes |
| Vuelos | Configurar, buscar, gestionar reservas | Buscar, ver resultados, reservar |
| Hoteles | Configurar, buscar, gestionar reservas | Buscar, ver detalles, reservar |
| Paquetes | Crear y gestionar paquetes turísticos | Ver y reservar paquetes |
| Pagos | Procesar pagos, ver reportes | Seleccionar método de pago |
| Clientes | Ver lista de clientes | Registrarse al reservar |
| Soporte | Ver mensajes de contacto | Enviar mensajes de contacto |
| Preguntas frecuentes | Crear y editar FAQ | Leer FAQ |

---

## 6. Conclusión

Flight Epic es un sistema completo de reservas de viajes que permite:

- A los **clientes** buscar y reservar vuelos, hoteles y paquetes turísticos de forma sencilla desde una página web atractiva y fácil de usar.
- A los **empleados de Flight Epic** gestionar todo el negocio desde un panel administrativo: configurar aerolíneas, hoteles, paquetes, procesar pagos, ver reportes y atender a los clientes.

Los dos sistemas trabajan juntos para ofrecer una experiencia de reserva de viajes fluida y profesional.

---

*Documento creado para Flight Epic - Sistema de Reservas de Viajes*