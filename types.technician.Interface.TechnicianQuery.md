[Technical Downtime Manager --Frontend](../wiki/modules) / [types/technician](../wiki/types.technician) / TechnicianQuery

# Interface: TechnicianQuery

Defined in: [src/types/technician.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/technician.ts#L25)

Represents a query for searching technicians.

## Extends

- [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams).[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

## Indexable

\[`key`: `string`\]: `undefined` \| `string` \| `number`

## Properties

### exp\_years?

> `optional` **exp\_years**: `number`

Defined in: [src/types/technician.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/technician.ts#L27)

The number of years of experience the technician has.

***

### id\_user?

> `optional` **id\_user**: `string`

Defined in: [src/types/technician.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/technician.ts#L26)

The unique identifier of the user.

***

### page

> **page**: `number`

Defined in: [src/services/routes/types.ts:33](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/routes/types.ts#L33)

#### Inherited from

`PaginationQuery.page`

***

### size

> **size**: `number`

Defined in: [src/services/routes/types.ts:34](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/routes/types.ts#L34)

#### Inherited from

`PaginationQuery.size`

***

### specialty?

> `optional` **specialty**: `string`

Defined in: [src/types/technician.ts:28](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/technician.ts#L28)

The specialty or area of expertise of the technician.
