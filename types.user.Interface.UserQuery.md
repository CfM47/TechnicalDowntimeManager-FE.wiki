[Technical Downtime Manager --Frontend](../wiki/modules) / [types/user](../wiki/types.user) / UserQuery

# Interface: UserQuery

Defined in: [src/types/user.ts:41](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/user.ts#L41)

Represents the query parameters for fetching user data.
Extends the base query parameters with additional user-specific fields.

## Extends

- [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams)

## Indexable

\[`key`: `string`\]: `undefined` \| `string` \| `number`

## Properties

### id?

> `optional` **id**: `string`

Defined in: [src/types/user.ts:42](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/user.ts#L42)

The unique identifier of the user.

***

### id\_department?

> `optional` **id\_department**: `string`

Defined in: [src/types/user.ts:44](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/user.ts#L44)

The identifier of the department the user belongs to.

***

### name?

> `optional` **name**: `string`

Defined in: [src/types/user.ts:43](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/user.ts#L43)

The name of the user.

***

### role?

> `optional` **role**: `string`

Defined in: [src/types/user.ts:45](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/user.ts#L45)

The role of the user within the organization.
