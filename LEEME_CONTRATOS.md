# Contrato de colaboración automático

Copia estas carpetas encima de tu proyecto (respetando las rutas) y luego:

1. `cd backend && npm install`   (agrega `docx` y `pdfkit`)
2. Reinicia el backend: al arrancar crea solo las columnas y la tabla nuevas.
   (Opcional: ejecutar `backend/db/22_contratos_cliente.sql` en Supabase hace lo mismo.)
3. `cd web && npm run dev`

Dónde se usa: Clientes > Consultar > sección "Contrato de colaboración".

Datos fijos de M&M (representante, NIT, dirección, teléfonos): `backend/src/config/empresa.js`.
Texto del contrato: `backend/src/services/contratos/plantillaColaboracion.js` (si lo cambias, sube VERSION).
