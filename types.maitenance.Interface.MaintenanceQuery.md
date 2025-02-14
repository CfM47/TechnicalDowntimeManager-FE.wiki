[Technical Downtime Manager --Frontend](../wiki/modules) / [types/maitenance](../wiki/types.maitenance) / MaintenanceQuery

# Interface: MaintenanceQuery

Defined in: [src/types/maitenance.ts:33](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L33)

Represents a query for maintenance records.

## Extends

- [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams).[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

## Indexable

\[`key`: `string`\]: `undefined` \| `string` \| `number`

## Properties

### cost?

> `optional` **cost**: `number`

Defined in: [src/types/maitenance.ts:38](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L38)

The cost of the maintenance.

***

### date?

> `optional` **date**: `string`

Defined in: [src/types/maitenance.ts:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L36)

The date of the maintenance.

***

### id\_equipment?

> `optional` **id\_equipment**: `string`

Defined in: [src/types/maitenance.ts:35](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L35)

The ID of the equipment being maintained.

***

### id\_technician?

> `optional` **id\_technician**: `string`

Defined in: [src/types/maitenance.ts:34](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L34)

The ID of the technician performing the maintenance.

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

### type?

> `optional` **type**: `string`

Defined in: [src/types/maitenance.ts:37](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L37)

The type of maintenance performed.
