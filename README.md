# Farmacia - Inventario por lotes y vencimientos 
Estudiante: Daysi Nicolle Velasquez Chaver 

Sistema para control de inventario por lotes con fechas y vencimientos

# Tablas 
- categorias , productos (nombre, categoria_id, precio, requiere_receta)
- proveedores , lotes (producto_id, proveedor_id, numero_lote, fecha_vencimiento, cantidad)
- Ventas (fecha, total, usuario_id) 
- detalle_venta (venta_id, lote_id, cantidad, precio).

# Reglas de negocio 
1. No vender lotes vencidos
2. Descontar del lote que vence antes
3. Stock nunca negativo

#  Flujo del sistema
1. El cliente o empleado busca un producto.
2. El sistema verifica el stock y la fecha de vencimiento en la tabla lotes.
3. La empresa registra la venta en la tabla ventas, ligada a un usuario y a un cliente.
4. El sistema descuenta automáticamente del inventario (lotes y productos) y guarda el detalle en detalle_venta.

# Reto propio 
- GET /lotes/por-vencer?dias=30
- Reporte valor inventario por categoría

# Diagramas 
- diagrama_ER.png
- diagrama_UML.png

 # Capturas del sistema
<img width="1366" height="720" alt="Captura de pantalla 2026-11-30 152158" src="https://github.com/user-attachments/assets/f6792289-0dd4-48c6-9f5b-5fad8d893713" />
<img width="1366" height="729" alt="Captura de pantalla 2026-11-30 151646" src="https://github.com/user-attachments/assets/7907eb98-3662-456e-a207-34c41e4ca2c8" />
<img width="1366" height="720" alt="Captura de pantalla 2026-11-30 151559" src="https://github.com/user-attachments/assets/ede03808-0138-4fc6-ba7f-1619bfd0ca75" />
<img width="1366" height="720" alt="Captura de pantalla 2026-11-30 151406" src="https://github.com/user-attachments/assets/5f4c47a7-9ea3-434a-ae89-16724854e89a" />
<img width="1366" height="720" alt="Captura de pantalla 2026-11-30 151236" src="https://github.com/user-attachments/assets/a785a626-4ac3-4d1f-9908-f4503a649886" />
<img width="1366" height="720" alt="02-dashboard" src="https://github.com/user-attachments/assets/2539008a-98b9-4dd4-830a-4c0d5a02f495" />
<img width="1366" height="720" alt="01-login" src="https://github.com/user-attachments/assets/d35a9905-b70f-4d44-ae09-c6c4fcefd48e" />
