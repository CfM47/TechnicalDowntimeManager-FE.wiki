[Technical Downtime Manager --Frontend](../wiki/modules) / [types/equipment](../wiki/types.equipment) / EquipmentQuery

# Interface: EquipmentQuery

Defined in: [src/types/equipment.ts:57](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L57)

Represents a query for equipment.

## Extends

- [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams).[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

## Indexable

\[`key`: `string`\]: `undefined` \| `string` \| `number`

## Properties

### acquisition\_date?

> `optional` **acquisition\_date**: `string`

Defined in: [src/types/equipment.ts:63](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L63)

The date when the equipment was acquired.

***

### id?

> `optional` **id**: `string`

Defined in: [src/types/equipment.ts:58](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L58)

The unique identifier of the equipment.

***

### id\_department?

> `optional` **id\_department**: `string`

Defined in: [src/types/equipment.ts:62](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L62)

The identifier of the department to which the equipment belongs.

***

### name?

> `optional` **name**: `string`

Defined in: [src/types/equipment.ts:59](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L59)

The name of the equipment.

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

### status?

> `optional` **status**: `string`

Defined in: [src/types/equipment.ts:61](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L61)

The current state or condition of the equipment.

***

### type?

> `optional` **type**: `string`

Defined in: [src/types/equipment.ts:60](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/equipment.ts#L60)

The type or category of the equipment.
