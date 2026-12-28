# erp-pymes-api v1.0.0

Primera versión estable del mini ERP para pymes de Santa Cruz de la Sierra: proveedores, clientes, compras, facturación y cuentas por pagar y por cobrar en un solo lugar, con importes en bolivianos (Bs) y reportes para que el dueño sepa cuánto debe, cuánto le deben y si le alcanzará la plata en las próximas semanas.

## Funcionalidades principales

- **Proveedores y clientes** con NIT sin duplicados, contacto, ciudad y días de crédito.
- **Compras** al contado o a crédito con cuentas por pagar que vencen solas; pagos parciales por efectivo, transferencia, QR, cheque o depósito.
- **Facturación** con número correlativo, descuento, débito fiscal del 13 % y libro de ventas; las facturas a crédito generan cuentas por cobrar.
- **Control de crédito**: no se vende a crédito a clientes con cuentas vencidas sin autorización del admin, que queda registrada.
- **Antigüedad de saldos** por pagar y por cobrar, por tramos y por proveedor o cliente.
- **Reportes del dueño**: resumen del período por día o mes (lo facturado separado de la caja) y flujo de caja proyectado semana a semana con alertas de saldo negativo.
- **Usuarios y roles** (admin, contador, vendedor) con JWT y permisos por rol en toda la API.
- **Guardado en archivo JSON** con escritura atómica: nada se pierde al reiniciar y un archivo dañado nunca se sobrescribe.
- **Empresa de ejemplo**: `npm run seed` crea *Distribuidora Monte Grande S.R.L.* con 90 días de compras, facturas, cobranzas y pagos, un cliente moroso y un proveedor pagado con atraso.

## Cómo ejecutarlo

Requiere Node.js 20 o superior.

```bash
git clone https://github.com/Angellec21/erp-pymes-api.git
cd erp-pymes-api
npm install
npm run seed    # empresa de ejemplo en data/erp.json
npm start       # http://localhost:3000
```

Usuarios de demostración: `admin` / `demo-admin-2026`, `contador` / `demo-contador-2026`, `vendedor` / `demo-vendedor-2026` (solo para pruebas locales).

## Calidad

- **120 pruebas** automáticas con Jest y Supertest sobre servicios, API, permisos, persistencia y datos de ejemplo.
- CI en GitHub Actions con Node 20, 22 y 24 en cada push y pull request.

Detalle completo en el [CHANGELOG](https://github.com/Angellec21/erp-pymes-api/blob/main/CHANGELOG.md).
