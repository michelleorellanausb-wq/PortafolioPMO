# Seguridad y publicación

## Seguridad
- El modelo **no tiene roles RLS** definidos (no existe la carpeta `definition/roles`).
- El acceso se controla con los roles del área de trabajo y las audiencias de la aplicación.
- Los roles Administrador, Miembro y Colaborador del área de trabajo ven todo el contenido; los consumidores deben acceder solo mediante la aplicación.

## Power BI Service
| Elemento | Configuración |
|---|---|
| Área de trabajo | Operaciones |
| Distribución | Aplicación del área de trabajo, con audiencias |
| Credenciales | OAuth2, cuenta organizacional *(pendiente: cuenta de servicio)* |
| Actualización programada | *(completar horario)* |

## Flujo de publicación
1. Publicar desde Power BI Desktop en **Operaciones** → **Reemplazar**.
2. Revisar el informe en el área de trabajo.
3. **Actualizar aplicación**.

No eliminar el informe para volver a subirlo: se pierden enlaces, suscripciones y la configuración de la aplicación.
