---
title: Extractos bancarios
audience:
  - developers
status: draft
---

# Extractos bancarios

Un **extracto bancario** (`statement`) es un movimiento individual de
una cuenta bancaria sincronizada con FacturaDirecta. Cada cargo o
ingreso del banco genera un statement con su fecha, importe y concepto.

El recurso se centra en la **conciliación**: vincular cada statement
con el asiento contable correspondiente (cobro de factura, pago de
gasto, etc.) para mantener la contabilidad alineada con el banco.

> En los ejemplos de esta página, los UUIDs (`sta_…`, `tra_…`,
> `inv_…`, `bil_…`, `ban_…`) son ilustrativos. Cada empresa tiene los
> suyos; sustitúyelos por los identificadores reales que devuelve la
> API.

## Los statements no se crean por API

Los statements los **importa el sistema automáticamente** mediante la conexión
con el banco o la importación de extractos en CSV. La API pública solo expone
**lectura y conciliación**: no hay `POST /statements` ni
`DELETE /statements/{id}`. Para crear un statement nuevo hay que pasar
por los flujos de importación bancaria de la interfaz.

## Estados del statement

`state` toma tres valores:

- **`pending`** — recién importado, sin conciliar. Aparece en el panel
  de conciliación pendiente.
- **`reconciled`** — vinculado a un asiento contable. Su importe ya
  está reflejado en la contabilidad.
- **`ignored`** — marcado para no aparecer en pendientes (transferencias
  entre cuentas propias, comisiones que no se contabilizan, etc.).

El campo `ignore` complementa: cuando un statement está marcado como
ignorado, `state` pasa a `ignored` y el statement deja de contar como
pendiente (por ejemplo en `related.statements.pending` de los
[bancos](./banks.md)). El listado lo sigue devolviendo: filtra con
`state=pending` si solo quieres los que faltan por conciliar.

## Estructura

`StatementContent`:

| Campo | Tipo | Significado |
|---|---|---|
| `uuid` | string | Identificador del statement, prefijo `sta_`. |
| `date` | date | Fecha de la operación bancaria. |
| `title` | string | Concepto del movimiento (lo que dice el banco). |
| `amount` | number | Importe. **Positivo para ingresos, negativo para cargos**. |
| `currency` | string | Moneda del movimiento (ISO 4217). |
| `companyCurrencyAmount` | number | Importe convertido a la moneda de la empresa. |
| `balance` | number | Saldo disponible de la cuenta tras el movimiento, según la entidad. Positivo es dinero en el banco. `null` si el movimiento no lo trae (importado sin saldo, o banco de Stripe). |
| `bookedBalance` | number | Saldo contable de la cuenta tras el movimiento, según la entidad, cuando difiere del disponible. `null` si la entidad no lo informa. |
| `state` | enum | `pending`/`reconciled`/`ignored`. |
| `bank` | string | ID del banco propio del statement (`ban_*`). |
| `ignore` | boolean | Si está marcado como ignorado. |
| `matchedDocument` | string \| null | ID del asiento contable (`tra_*`) con el que está conciliado el movimiento. Es `null` cuando no está conciliado o cuando el asiento se ha borrado. |
| `notes` | string | Notas libres. |
| `sourceKey` | string | Identificador del statement en la fuente externa (banco). |

## Operaciones

- [Lista de extractos](#lista-de-extractos)
- [Obtener un extracto](#obtener-un-extracto)
- [Conciliar con asiento existente](#conciliar-con-asiento-existente)
- [Conciliar creando nuevo asiento](#conciliar-creando-nuevo-asiento)
- [Desconciliar](#desconciliar)

## Lista de extractos

`GET /{companyId}/statements` devuelve los extractos bancarios de la
empresa, paginados.

**Parámetros de consulta específicos:**

- **`minDate`**, **`maxDate`** — rango por fecha de la operación.
- **`bank`** — ID del banco propio (`ban_*`).
- **`currency`** — código ISO 4217.
- **`minAmount`**, **`maxAmount`** — rango de importe.
- **`matchedDocument`** — ID de un asiento contable (`tra_*`). Devuelve
  el movimiento conciliado con ese asiento. Si el asiento está borrado o
  no existe, el resultado queda vacío.
- **`state`** — filtrar por estado (`pending`, `reconciled`, `ignored`).
- **`sortBy`** — campo de orden.

**Parámetros globales aceptados:**

Acepta además los parámetros estándar `offset`, `limit`,
`minCreationDate`, `maxCreationDate`, `minModificationDate`,
`maxModificationDate` y el header `accept-version`. Ver
[Paginación](../guides/pagination.md) y
[Autenticación](../guides/authentication.md).

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" \
  "https://app.facturadirecta.com/api/$COMPANY_ID/statements?state=pending&bank=ban_5e7d8a31-9c4b-4f6e-a1d3-2b5c7e9f1a4d&limit=50"
```

Movimiento conciliado con un asiento concreto:

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" \
  "https://app.facturadirecta.com/api/$COMPANY_ID/statements?matchedDocument=tra_3a8f1e29-4d7b-4c5e-9a2f-6d8b1c4e7a5f"
```

## Obtener un extracto

`GET /{companyId}/statements/{id}` devuelve un statement por ID.

**Parámetros globales aceptados:** `accept-version`.

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" \
  "https://app.facturadirecta.com/api/$COMPANY_ID/statements/sta_2c7f4e91-8d3a-4b5c-9e1f-6a2d8b4c3e5f"
```

## Conciliar con asiento existente

`PUT /{companyId}/statements/{id}/reconciliation` vincula el statement
con un asiento contable (`transaction`) **que ya existe** en
contabilidad. Útil cuando el cobro o pago ya está registrado en la BD
(por ejemplo, porque registraste el pago de una factura con
`POST /bills/{id}/payments` y luego importas el extracto bancario).

**Parámetros del body:**

- **`transactionId`** (obligatorio) — ID del asiento contable a
  vincular (`tra_*`).

**Notas:**

- Tras la conciliación, `state` pasa a `reconciled`.
- El asiento debe tener un apunte en el banco del statement (con
  `document` igual al ID del banco) por el importe del movimiento.
- Si el statement ya está conciliado con otro asiento, la operación
  responde `409` y no lo cambia. Para pasarlo a otro asiento,
  [desconcílialo](#desconciliar) antes.
- Un asiento corresponde a **un solo movimiento de cada banco**: si ya
  está conciliado con otro statement del mismo banco, la operación
  responde `409`. Un traspaso entre dos bancos propios se concilia con
  un statement en cada banco.
- Repetir la conciliación con el mismo asiento responde `200` y no
  cambia nada.

**Parámetros globales aceptados:** `accept-version`.

###### Ejemplo de request JSON

```json
{
  "transactionId": "tra_3a8f1e29-4d7b-4c5e-9a2f-6d8b1c4e7a5f"
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" -X PUT \
  -d '{"transactionId":"tra_3a8f1e29-4d7b-4c5e-9a2f-6d8b1c4e7a5f"}' \
  "https://app.facturadirecta.com/api/$COMPANY_ID/statements/sta_2c7f4e91-8d3a-4b5c-9e1f-6a2d8b4c3e5f/reconciliation"
```

## Conciliar creando nuevo asiento

`POST /{companyId}/statements/{id}/reconciliation` concilia el
statement **creando un asiento contable nuevo** en la misma operación.
Útil cuando el cobro o pago aún no está registrado y quieres reflejarlo
en la contabilidad como parte de la conciliación. El asiento se crea con
la fecha del statement y queda vinculado a él.

Hay dos formas de indicar el asiento, excluyentes entre sí.

### Con el documento que cobra o paga (`document`)

Envía el ID de la factura de venta, factura de compra o nómina que el
movimiento cobra o paga y la API construye el asiento, igual que el
pago que registra `POST /bills/{id}/payments`:

- el apunte del banco lleva el importe del movimiento en la moneda del
  banco y su contravalor en la moneda de la empresa (los del statement);
- el apunte del documento salda el documento (o el importe que indiques
  en `amount`);
- si ambos importes no coinciden en moneda de la empresa, la diferencia
  va a la cuenta de diferencias positivas o negativas de cambio de la
  configuración contable.

Es la forma recomendada, y la más sencilla cuando el banco, el
documento o ambos están en una moneda distinta de la de la empresa:
no hace falta calcular ningún importe.

**Parámetros del body:**

- **`document`** (obligatorio en este modo) — ID del documento
  (`inv_`, `bil_` o `par_`). Debe ser definitivo (no borrador) y tener
  saldo pendiente.
- `amount` (opcional) — importe aplicado al documento, en la moneda del
  documento, para un cobro o pago parcial. Solo se admite cuando el
  documento y el banco están en monedas distintas; por defecto se salda
  el pendiente del documento.
- `title` (opcional) — título del asiento. Por defecto, el concepto del
  statement.

**Reglas:**

- El sentido del movimiento debe corresponder al saldo del documento:
  un ingreso cobra una factura de venta (o devuelve el pago de una
  compra o nómina con saldo a favor); un cargo paga una compra o nómina
  (o devuelve el cobro de una factura de venta abonada).
- Si el documento y el banco están en la **misma moneda**, el importe
  aplicado al documento es el del movimiento: si no coincide con el
  pendiente, el documento queda con saldo (cobro parcial o exceso).
- Si están en **monedas distintas**, se salda el pendiente del
  documento salvo que indiques `amount`. El contravalor del movimiento
  en moneda de la empresa es el que FacturaDirecta calculó al importar
  el statement (`companyCurrencyAmount`).

### Con los apuntes del asiento (`lines`)

Para cualquier otro caso (comisiones, transferencias entre cuentas,
movimientos que saldan varios documentos), envía las líneas contables
completas del asiento.

**Parámetros del body:**

- **`lines`** (obligatorio en este modo) — array de líneas del asiento
  contable. Cada línea tiene:
  - `account` (obligatorio) — cuenta contable.
  - `document` (opcional) — ID del documento al que se imputa (factura,
    gasto, banco propio).
  - `debit` o `credit` (uno de los dos) — importe en la moneda de la
    contabilidad de la empresa.
  - `currencyDebit` o `currencyCredit` — importe en la moneda original
    del movimiento (puede coincidir con `debit`/`credit` si la moneda
    es la misma).
  - `currency` — código ISO 4217.
- `title` (opcional) — título del asiento. Por defecto, el concepto del
  statement.

Las líneas deben **cuadrar contablemente** (total de debits = total de
credits) e incluir un apunte en la cuenta del banco con `document`
igual al ID del banco, en el sentido del movimiento (debe en un
ingreso, haber en un cargo).

**Notas:**

- Tras la conciliación, `state` pasa a `reconciled`.
- El asiento creado se vincula automáticamente al statement.

**Parámetros globales aceptados:** `accept-version`.

###### Ejemplo de request JSON

Conciliar un cargo con la factura de compra que paga (la API construye
el asiento; vale igual con un banco en dólares y una factura en euros):

```json
{
  "document": "bil_4a9c2e58-3b1f-4d6a-8e2c-7f1a9b3d5c4e"
}
```

Conciliar un ingreso enviando los apuntes (cobro de factura de venta),
heredado del ejemplo `reconcileReceive` del openapi:

```json
{
  "lines": [
    {
      "account": "572000",
      "document": "ban_5e7d8a31-9c4b-4f6e-a1d3-2b5c7e9f1a4d",
      "debit": 121,
      "credit": null,
      "currencyDebit": 121,
      "currencyCredit": null,
      "currency": "EUR"
    },
    {
      "account": "430000",
      "document": "inv_8a3c2f15-7b4e-4d6a-9c1f-5e2d8b3c4a7f",
      "debit": null,
      "credit": 121,
      "currencyDebit": null,
      "currencyCredit": 121,
      "currency": "EUR"
    }
  ]
}
```

Conciliar un cargo enviando los apuntes (pago de factura de compra),
heredado del ejemplo `reconcileSend`:

```json
{
  "lines": [
    {
      "account": "572000",
      "document": "ban_5e7d8a31-9c4b-4f6e-a1d3-2b5c7e9f1a4d",
      "debit": null,
      "credit": 121,
      "currencyDebit": null,
      "currencyCredit": 121,
      "currency": "EUR"
    },
    {
      "account": "400000",
      "document": "bil_4a9c2e58-3b1f-4d6a-8e2c-7f1a9b3d5c4e",
      "debit": 121,
      "credit": null,
      "currencyDebit": 121,
      "currencyCredit": null,
      "currency": "EUR"
    }
  ]
}
```

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json" \
  -d '@reconcile.json' \
  "https://app.facturadirecta.com/api/$COMPANY_ID/statements/sta_2c7f4e91-8d3a-4b5c-9e1f-6a2d8b4c3e5f/reconciliation"
```

## Desconciliar

`DELETE /{companyId}/statements/{id}/reconciliation` rompe el vínculo
entre el statement y su asiento contable. El statement vuelve a estado
`pending`.

**Notas:**

- El asiento contable asociado **no se borra**, solo se desvincula del
  statement. Si el asiento fue creado por
  `reconcileStatementWithNewTransaction`, puede quedar huérfano; bórralo
  manualmente si ya no aplica.

**Parámetros globales aceptados:** `accept-version`.

###### Copy as cURL

```shell
curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -X DELETE \
  "https://app.facturadirecta.com/api/$COMPANY_ID/statements/sta_2c7f4e91-8d3a-4b5c-9e1f-6a2d8b4c3e5f/reconciliation"
```

## Recomendaciones

- **Para conciliar pagos ya registrados** (típico: pago de factura ya
  hecho con `POST /bills/{id}/payments`), usa
  [conciliar con asiento existente](#conciliar-con-asiento-existente).
  El asiento ya existe; solo hay que enlazarlo.
- **Para conciliar el cobro o pago de un documento que aún no está
  registrado**, usa
  [conciliar creando nuevo asiento](#conciliar-creando-nuevo-asiento)
  con `document`: la API construye el asiento, también cuando el banco
  o el documento están en otra moneda.
- **Para conciliar movimientos sin documento** (transferencias varias,
  comisiones, devoluciones), usa la misma operación enviando las
  líneas contables del asiento a crear (`lines`).
- **Para localizar el movimiento de un asiento conciliado**, usa
  `matchedDocument=<id-asiento>`. El filtro solo devuelve una relación
  vigente. Si borras el asiento, el movimiento vuelve a estar pendiente,
  `matchedDocument` pasa a `null` en la respuesta y el filtro deja de
  devolverlo.
- **No abusar de `ignored`**: úsalo para movimientos que realmente no
  deben afectar a contabilidad (transferencias entre cuentas propias,
  movimientos de cobertura). Para movimientos relevantes, concilia
  aunque sea con un asiento contable simple.

## Errores comunes

- `400` — `minDate` o `maxDate` es una fecha que no existe, como
  `2026-02-30`. Ver [Fechas que no existen](../guides/errors.md#fechas-que-no-existen-400).
- `400 ValidationError` — líneas que no cuadran (debits ≠ credits) en
  `reconcileWithNewTransaction`.
- `400 ValidationError` — en `reconcileWithNewTransaction` con
  `document`, el documento es un borrador, no tiene saldo pendiente o
  el sentido del movimiento (ingreso o cargo) no corresponde a su saldo.
- `400` — al conciliar con un asiento existente, `transactionId` no
  existe en la empresa, está borrado, no tiene ningún apunte en el
  banco del statement o su importe no coincide con el del movimiento.
- `400` — al conciliar creando un asiento nuevo, el statement ya está
  conciliado. Desconcilia primero.
- `404 Not Found` — el statement no existe en la empresa.
- `409 Conflict` — al conciliar con un asiento existente, el statement
  ya está conciliado con otro asiento, o el asiento ya está conciliado
  con otro statement del mismo banco. Desconcilia primero.

Ver [Errores y validaciones](../guides/errors.md) para el formato
general.

## Referencia exhaustiva

Esta página cubre los matices funcionales y los casos típicos. Para la
referencia exhaustiva de todos los campos del body y la respuesta,
consulta el [explorador de la API](https://www.facturadirecta.com/desarrolladores/api/explorador/) o el
[openapi crudo](https://app.facturadirecta.com/openapi.json).

## Endpoints

| Método | Path | operationId | Scopes | Descripción |
|---|---|---|---|---|
| GET | `/{companyId}/statements` | `getStatements` | `statements:read` | Lista de extractos bancarios |
| GET | `/{companyId}/statements/{id}` | `getStatement` | `statements:read` | Obtener un extracto bancario |
| POST | `/{companyId}/statements/{id}/reconciliation` | `reconcileStatementWithNewTransaction` | `statements:write` | Conciliar extracto bancario creando un nuevo asiento contable |
| PUT | `/{companyId}/statements/{id}/reconciliation` | `reconcileStatement` | `statements:write` | Conciliar extracto bancario con asiento contable existente |
| DELETE | `/{companyId}/statements/{id}/reconciliation` | `unreconcileStatement` | `statements:write` | Desconciliar extracto bancario |

## Scopes

- **`statements:read`** — Lectura de extractos bancarios.
- **`statements:write`** — Conciliación de extractos bancarios.
