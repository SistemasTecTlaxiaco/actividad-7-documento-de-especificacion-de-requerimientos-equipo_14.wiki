## ⚙️ Requisitos No Funcionales — Proyecto MataGame

| **Categoría** | **Código** | **Descripción del Requisito No Funcional** | **Prioridad** |
|----------------|-------------|---------------------------------------------|----------------|
| **Rendimiento** | RNF-01 | El sistema deberá procesar solicitudes simultáneas de al menos 50 usuarios sin afectar la estabilidad del servicio. | Alta |
|  | RNF-02 | Las respuestas del sistema no deberán superar los 3 segundos en operaciones comunes. | Alta |
|  | RNF-03 | La base de datos deberá estar optimizada mediante índices y consultas eficientes. | Media |
| **Seguridad** | RNF-04 | Implementar autenticación segura mediante usuario y contraseña encriptada. | Alta |
|  | RNF-05 | Almacenar los datos personales y laborales de manera cifrada. | Alta |
|  | RNF-06 | Solo los usuarios autenticados podrán modificar información o publicar ofertas. | Alta |
|  | RNF-07 | Implementar control de roles (administrador, empresa, usuario) con permisos diferenciados. | Alta |
| **Usabilidad** | RNF-08 | La interfaz deberá ser intuitiva y adaptable a distintos dispositivos (PC, tablet, móvil). | Alta |
|  | RNF-09 | Utilizar íconos y colores representativos que faciliten la navegación. | Media |
|  | RNF-10 | Las funciones principales deberán ser accesibles en un máximo de tres clics. | Media |
| **Mantenibilidad** | RNF-11 | El código fuente deberá estar documentado y modularizado. | Alta |
|  | RNF-12 | Las actualizaciones deberán poder realizarse sin afectar el funcionamiento general. | Alta |
|  | RNF-13 | Seguir estándares de programación (por ejemplo, MVC) para facilitar el mantenimiento. | Media |
| **Disponibilidad y Confiabilidad** | RNF-14 | El sistema deberá estar disponible al menos el 95% del tiempo. | Alta |
|  | RNF-15 | Deberá contar con copias de seguridad automáticas para recuperación ante fallos. | Alta |
|  | RNF-16 | Registrar automáticamente los errores críticos en un log. | Media |
| **Portabilidad** | RNF-17 | El sistema deberá ejecutarse en navegadores modernos (Chrome, Firefox, Edge). | Alta |
|  | RNF-18 | La interfaz deberá adaptarse a diferentes resoluciones de pantalla. | Media |
|  | RNF-19 | El sistema deberá poder implementarse tanto en entornos locales como en la nube. | Media |
| **Escalabilidad** | RNF-20 | Permitir agregar nuevos módulos o funcionalidades sin rediseñar la arquitectura. | Alta |
|  | RNF-21 | La base de datos deberá soportar crecimiento progresivo sin degradar el rendimiento. | Alta |
| **Compatibilidad** | RNF-22 | Ser compatible con sistemas operativos Windows, Linux y Android (versión web). | Media |
|  | RNF-23 | Permitir integración futura con servicios externos (correo, redes sociales). | Media |

---

✅ **Conclusión:**  
Los requisitos no funcionales de **MataGame** garantizan la calidad, rendimiento, seguridad y usabilidad del sistema, asegurando una experiencia estable y confiable tanto para los usuarios como para las empresas del entorno gamer.
