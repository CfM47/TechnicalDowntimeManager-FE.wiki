[Technical Downtime Manager --Frontend](../wiki/modules) / [lib/utils](../wiki/lib.utils) / formatDate

# Function: formatDate()

> **formatDate**(`dateString`, `format`, `locale`): `string`

Defined in: [src/lib/utils.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/lib/utils.ts#L26)

Formatea una fecha usando Day.js

## Parameters

### dateString

La fecha en formato ISO o un objeto Date

`string` | `Date`

### format

`string` = `'DD/MM/YYYY'`

El formato deseado (opcional)

### locale

`string` = `'es'`

El idioma (opcional, por defecto 'es')

## Returns

`string`

- Fecha formateada
