# 🎉 Novedades — Versión 1.0.0 (web)

**Primera versión estable del ERP.** Lleva meses trabajando en producción: el taller desde octubre, Pedidos desde el 21 de
noviembre y la vista del Simulador desde el 30 de noviembre. Esta versión no cambia nada de lo que ves: es la 0.9.53 con su
número definitivo.

---

## 🔢 Cómo se numeran las versiones desde ahora

- **1.0.1, 1.0.2…**: arreglos.
- **1.1.0, 1.2.0…**: cosas nuevas.
- **2.0.0**: solo si algún día cambia algo que obligue a trabajar de otra forma.

El número sale abajo en la web. Si ves uno nuevo, pulsa F5 para cargar la versión.

---

## 📦 Lo último que se ha incluido (versiones 0.9.51 a 0.9.53)

**Vista «Simulador» en Pedidos**
- Arriba a la derecha de Pedidos está el selector **«Pedidos | Simulador (n)»**. El número son las líneas que aún no tienen IMEI.
- Las líneas salen como en Pedidos: el IMEI reservado en tenue, los avisos, la caja y el detalle al pulsar la fila.
- Es de **solo lectura**: el IMEI se teclea en el Simulador, como siempre. El ERP lo lee cada 5 minutos.

**Reserva de teléfonos para las webs y el Simulador**
- El ERP aparta un teléfono para cada línea sin IMEI, siempre del mismo formato (SIM o eSIM). Prueba en este orden:
  1. el mismo SKU que pide la línea;
  2. un C del mismo color y, después, de otro color (si la línea pide A o A100);
  3. un N/A del mismo color, pida el grado que pida;
  4. un B del mismo color y, después, de otro color (si la línea pide A o A100);
  5. un N/A de otro color.
- El teléfono reservado pasa a «Pedidos realizados» en NSYS, así que ya no cuenta como stock.
- Si en el Simulador se teclea otro IMEI o se borra la línea, el reservado vuelve solo a su caja.

**Devoluciones de clientes**
- Cuando un cliente devuelve un teléfono y se registra la devolución en NSYS, el teléfono ya no vuelve a «Pedidos realizados» por
  la venta de antes.
- Si ya lo había vuelto a pasar, vuelve solo a su caja o a «sin localización».
- La venta deshecha deja de dar el aviso «IMEI en otro pedido».
