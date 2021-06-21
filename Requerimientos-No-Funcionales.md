Ofercompas deberá comprender los siguientes requisitos no funcionales:

## RNF01 Seguridad: 
El SPOE requiere de un inicio de sesión para la autenticación de usuarios dentro del sistema; Además de un token para la autorización

## RNF02 Mantenibilidad: 
El SPOE contará con un diseño detallado sobre los distintos subsistemas que interoperan para él, además de que a nivel del código se hará uso de buenas prácticas y nombres descriptivos 

## RNF03 Desempeño: 
El servidor backend del SPOE dividirá las tareas de manejo de archivos y persistencia de datos en servicios separados para apoyar a un mejor desempeño del sistema en general, además de servirse de procedimientos almacenados para una ejecución más eficiente de consultas a la base de datos

## RNF04 Disponibilidad: 
El servidor SPOE se encontrará en un equipo dedicado para poder acceder a él cualquier día de la semana a cualquier hora, sujeto a tiempos de mantenimiento aún no especificados
