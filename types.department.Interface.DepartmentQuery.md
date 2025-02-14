[Technical Downtime Manager --Frontend](../wiki/modules) / [types/department](../wiki/types.department) / DepartmentQuery

# Interface: DepartmentQuery

Defined in: [src/types/department.ts:8](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/department.ts#L8)

Represents query parameters as a key-value pair where the key is a string
and the value can be a string, number, or undefined.

## Extends

- [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams).[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

## Indexable

\[`key`: `string`\]: `undefined` \| `string` \| `number`

## Properties

### id?

> `optional` **id**: `string`

Defined in: [src/types/department.ts:9](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/department.ts#L9)

***

### name?

> `optional` **name**: `string`

Defined in: [src/types/department.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/department.ts#L10)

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
