[Technical Downtime Manager --Frontend](../wiki/modules) / [types/downtime](../wiki/types.downtime) / DowntimeQuery

# Interface: DowntimeQuery

Defined in: [src/types/downtime.ts:62](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L62)

Represents the query parameters for a downtime request.
Extends the `QueryParams` interface.

 DowntimeQuery

## Extends

- [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams)

## Indexable

\[`key`: `string`\]: `undefined` \| `string` \| `number`

## Properties

### cause?

> `optional` **cause**: `string`

Defined in: [src/types/downtime.ts:69](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L69)

The cause of the downtime.

***

### date?

> `optional` **date**: `string`

Defined in: [src/types/downtime.ts:66](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L66)

The date of the downtime.

***

### id\_dep\_receiver?

> `optional` **id\_dep\_receiver**: `string`

Defined in: [src/types/downtime.ts:67](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L67)

The ID of the department receiver.

***

### id\_equipment?

> `optional` **id\_equipment**: `string`

Defined in: [src/types/downtime.ts:65](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L65)

The ID of the equipment.

***

### id\_receiver?

> `optional` **id\_receiver**: `string`

Defined in: [src/types/downtime.ts:64](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L64)

The ID of the receiver.

***

### id\_sender?

> `optional` **id\_sender**: `string`

Defined in: [src/types/downtime.ts:63](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L63)

The ID of the sender.

***

### status?

> `optional` **status**: `string`

Defined in: [src/types/downtime.ts:68](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L68)

The status of the downtime.
