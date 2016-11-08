# ¿Que es openbravo?
OpenBravo POS es una aplicacion standalone que corre con java swing/awt y una base de datos, provee funcionalidad como control de tickets, inventarios, clientes, proveedores. Este software es aplicable a casi cualquier giro que use una caja registadora para cobrar y dar tickets.

# ¿Porque una nueva version de openbravo point of sale?
OpenBravo POS maneja en la base de datos las llaves primarias con tipos de columnas de tipo String (varchar), lo que significa una reduccion importante del performance, esto me motivo a tomar este software que funciona y llevarlo al siguiente paso, modificando la parte de persistencia y la base de datos Oracle para que se ejecute en una base de datos Oracle Express 10g sin problema alguno.

# ¿Y que se gana con las primary keys numericas?
Mejor performance en los queries, escalabilidad en el volumen de informacion que puede manejar la app, ahora puede manejar vario milloes de tickets sin problema alguno. Claro que no olvidemos correr estadisticas a Oracle Express de vez en diario en las noches para que la BD este al punto.

# ¿Cuales son los siguientes pasos?
1) Agregar un modulo de facturacion electronica para Mexico, donde puedan elegir entre varios PACs.

Saludos!
Dante Ortiz
