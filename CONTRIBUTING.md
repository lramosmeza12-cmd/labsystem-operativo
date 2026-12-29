# Desarrollo

Usa Node.js 24. Instala con npm ci y ejecuta npm run check y npm test antes de proponer cambios.

Las reglas de negocio se validan en src/domain.mjs dentro de transacciones. Al añadir un campo con referencias, actualiza el catálogo y las pruebas. Toda transición debe verificar el perfil, el estado y la versión. Añade migraciones versionadas para cambios de esquema y prueba la recuperación de una copia anterior.

No incluyas bases de datos, copias, secretos ni datos personales en commits. Este repositorio no declara una licencia pública. El propietario debe decidir las condiciones de distribución antes de publicarlo.
