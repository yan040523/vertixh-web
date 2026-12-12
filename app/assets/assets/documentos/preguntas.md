# Preguntas frecuentes

## ¿Necesito internet para vender?

No. Vertixh Pro funciona completo sin conexión: vendes, cobras, imprimes y cierras la caja igual. Cuando hay internet, la app sincroniza sola cada pocos minutos y sube todo al servidor. También puedes sincronizar cuando quieras con el botón de la nube, arriba a la derecha.

## ¿Cómo empiezo?

1. Instala la app y escribe el código de activación que te dio tu proveedor, o pulsa **¿No tienes código? Prueba gratis 30 días** y elige si tu negocio es una **tienda** o un **restaurante**.
2. Crea tu PIN de dueño (4 a 6 números). No lo compartas.
3. Carga tus productos: uno a uno, escaneando su código, o todos de golpe desde Excel en Productos → Importar desde Excel.
4. Abre la caja y empieza a vender.

## ¿Cómo pongo a vender a un dependiente en otro teléfono?

1. En tu teléfono, ve a Más → Usuarios y PIN y crea al dependiente como Cajero, con su propio PIN.
2. En el teléfono del dependiente, instala la app y escribe el mismo código de activación de tu negocio.
3. El dependiente entra con su PIN de cajero.

Activa siempre tu teléfono (el del dueño) primero. Cada teléfono cuenta como un dispositivo de tu plan.

## ¿Cómo veo desde mi teléfono lo que vende el dependiente?

Los dos teléfonos sincronizan solos cada 3 minutos cuando tienen internet. En Más → Turnos de caja ves cada turno: sus ventas, cómo se cobró, los gastos y el cuadre. Desde ahí puedes anular o corregir ventas sin abrir caja. También tienes los Reportes, el IPV y el panel web del dueño.

## Me equivoqué en una venta, ¿cómo la corrijo?

En Ventas del turno (o en Turnos de caja, si eres el dueño) toca la venta:

- **Anular venta:** la mercancía vuelve al inventario y el dinero deja de contar en la caja.
- **Editar venta:** cambia cantidades, quita o agrega productos y cobra de nuevo. La venta original queda anulada como "Venta editada" y la corregida la reemplaza en el mismo turno.

Solo el dueño o el jefe de turno pueden anular y editar.

## ¿Por qué no me deja vender un producto?

Porque no hay existencia suficiente. Vertixh Pro no deja vender lo que no hay. Dale entrada a la mercancía (en la ficha del producto → Entrada, o registrando la compra) y ya podrás venderlo.

Si es algo que se prepara al momento (pizzas, espaguetis, batidos, tragos…), activa en su ficha **"Se prepara al momento"**: no lleva existencia. Si además usas **Platos del turno**, el jefe tiene que habilitarlo en el turno con su cantidad; cuando se acaba sale "Agotado".

## ¿Cómo uso Vertixh Pro en un restaurante o cafetería?

Elige **Restaurante** en Más → Tipo de negocio. Aparecen las pestañas **Mesas** y **Cocina**:

1. **Mesas:** crea tus mesas en Más → Mesas y zonas; en la pestaña Mesas puedes verlas en cuadrícula o en el plano del salón.
2. **Tomar el pedido:** toca la mesa, agrega los platos (con nota si hace falta, por ejemplo "sin cebolla") y pulsa **A cocina**.
3. **Cocina:** la cocina ve solo lo que hay que preparar y marca cada plato **Listo**. Al camarero le avisa la app.
4. **Bebidas:** lo que tiene existencia (cervezas, refrescos, agua) **no pasa por cocina**: queda listo al momento para que el camarero lo lleve.
5. **Cobrar:** pide la cuenta y cóbrala entera o por partes. Si cobras servicio, fija el Cargo por servicio en Más → Mesas y zonas; al cobrar la app pregunta si se suma.

Crea a tu personal con los roles **Camarero** y **Cocina** en Más → Usuarios y PIN.

## ¿Qué son los platos del turno?

Para lo que se prepara al momento: al abrir el turno, el jefe habilita en Más → **Platos del turno** qué platos hay hoy y cuántos. Los dependientes solo pueden vender esos y la app avisa cuando se agotan. Al cerrar, el jefe decide qué pasa con lo que sobró: **pasa al turno siguiente**, es **merma** o **falta**. Hay un IPV del turno con todo eso.

Los platos que no se pueden contar de antemano (perros calientes, hamburguesas, batidos…) se habilitan **sin cantidad**, por categoría entera o uno a uno: se venden sin límite y la app los va contando. Se controlan por sus **insumos** (el pan, la carne, la leche) a través de la receta: al cerrar se cuenta lo que queda de cada insumo viendo lo que debería haber, y el faltante puede cargarse al dependiente. La app avisa cuando un insumo baja de su mínimo.

## ¿Pueden dos dependientes trabajar en el mismo turno con teléfonos distintos?

Sí. Cuando el segundo entra a Vender, la app le muestra el turno abierto por su compañero y pulsa **Unirme a este turno**. Las ventas de los dos van al mismo turno y a la misma caja, y uno solo hace el cierre.

## ¿Qué es la red local por WiFi?

Con todos los equipos en el mismo WiFi (el router del local o la zona WiFi de un teléfono), los pedidos llegan a la cocina en uno o dos segundos y **sin gastar datos**. En Más → Red local (WiFi) elige un equipo como **centro** (mejor la laptop o la PC del local, siempre encendida) y en los demás pulsa **Conectarse al centro**. La subida al servidor sigue igual, cada pocos minutos.

Si no conecta: quita la **VPN** de los teléfonos, comprueba que están en el mismo WiFi y, si el centro es una laptop con Linux, ejecuta una vez `sudo ufw allow 8787/tcp`. Pon la hora automática en todos los equipos.

## ¿Cómo hago mi menú o catálogo con QR?

En Más → Menú QR (Catálogo QR en las tiendas) activa el menú público. Tus clientes escanean el código y ven en su móvil tus productos **por categorías**, con precio, descripción y si hay existencia. Puedes:

- Poner un texto bajo el nombre (horario, dirección).
- Elegir **Recomendados de la casa** u **Ofertas**, que salen arriba en tarjetas de colores.
- Poner tu **WhatsApp**: el cliente arma su pedido en el menú y te lo envía con un toque.
- **Imprimir el cartel** con el QR o compartir el enlace.

La descripción de cada producto se escribe en su ficha. El menú se actualiza cuando sincronizas. Los costos nunca se muestran.

## ¿Cómo hago el cuadre al final del turno?

1. En la caja, menú de la caja → Cerrar caja: cuenta el efectivo y escribe lo que hay. La app te dice si sobra o falta.
2. Imprime el cuadre del día (menú de la caja → Imprimir cuadre del día).
3. Revisa el IPV (Más → IPV): inicio, entradas, vendido y final de cada producto. Puedes imprimirlo o descargarlo en PDF, Word o Excel.

## ¿Puedo cobrar en dólares?

Sí, en los planes Vertixh Pro y Empresa. Fija la tasa del día en Más → Tasa del USD. Al cobrar puedes combinar pagos: parte en USD y parte en CUP, en efectivo, Transfermóvil o EnZona. El vuelto se calcula solo.

## ¿Qué pasa si se me rompe o pierdo el teléfono?

Todo lo que ya se sincronizó está a salvo en el servidor. Instala la app en otro teléfono, escribe tu código de activación y entra con tu PIN: se baja todo. Lo único que se pierde es lo que no llegó a sincronizarse; por eso conviene tener internet de vez en cuando.

## ¿Puedo usar la app en varios negocios?

Sí. En Más → Salir de este negocio, el teléfono sube todo lo pendiente y queda libre. Después escribes el código de activación del otro negocio. Los datos de cada negocio quedan separados y guardados en el servidor.

## ¿Qué impresoras sirven?

- **En el teléfono:** impresoras térmicas Bluetooth de 58 u 80 mm (ESC/POS). Se emparejan en el Bluetooth del teléfono y se eligen en Más → Tickets e impresora.
- **En la computadora:** cualquier impresora instalada en el sistema.

El cajón de dinero se conecta a la impresora térmica y se abre solo al cobrar en efectivo.

## ¿Los reportes de impuestos sirven para la ONAT?

Son una estimación hecha con tus ventas, gastos y las tasas que configures. Te ayudan a preparar la declaración, pero revísalos con tu contador antes de presentarlos.

## ¿Cuánto cuesta Vertixh Pro?

Es un **pago único**, sin mensualidades. Con **50 USD** compras la aplicación y se activa el servicio con el plan Vertixh Inicio. Cada plan de arriba suma 50 USD:

- **Vertixh Inicio: 50 USD.** 1 dispositivo y 2 usuarios.
- **Vertixh Pro: 100 USD.** Hasta 3 dispositivos y 8 usuarios, con CUP y USD, compras, fiado, almacenes y contabilidad.
- **Vertixh Empresa: 150 USD.** Dispositivos y usuarios sin límite, varias tiendas y almacenes.

Las actualizaciones, el servicio técnico y otras configuraciones se acuerdan aparte con tu proveedor. Antes de pagar puedes probarla gratis 30 días.

## ¿Cómo compro o cambio mi plan?

En Más, toca la pastilla de tu plan arriba (por ejemplo "Vertixh Pro · 25 días") y pulsa **Escribir por WhatsApp** (+53 5925 2130). Te decimos cómo pagar y activamos el plan en cuanto se confirme el pago; después toca **Actualizar mi plan**. Para subir de plan pagas solo la diferencia.

## ¿Qué pasa si se termina mi prueba o una licencia por tiempo?

Tienes 7 días de gracia en los que todo sigue igual. Después, la app pasa a solo lectura: puedes ver tus datos y reportes, pero no vender, hasta que compres el plan. Tus datos no se borran. Con el pago único la licencia no vence.

## ¿Mis datos están seguros? ¿Quién los ve?

Tus datos son tuyos. Cada usuario entra con su PIN y solo ve lo que su rol permite (por ejemplo, el cajero no ve costos ni ganancias). El proveedor no vende ni comparte tus datos y solo los consulta si hace falta para darte soporte. Puedes pedir una copia completa de tus datos cuando quieras.

## ¿Cómo pido ayuda?

Escribe o llama a Yan Carlos Llamaret Gómez (Llamaret Developer): +53 5925 2130 (también WhatsApp) o yllamaretgomez@gmail.com. Tienes los botones en Más → Ayuda y contacto.
