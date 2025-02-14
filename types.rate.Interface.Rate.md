[Technical Downtime Manager --Frontend](../wiki/modules) / [types/rate](../wiki/types.rate) / Rate

# Interface: Rate

Defined in: [src/types/rate.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/rate.ts#L13)

Represents a rate given by a user to a technician.

## Properties

### comment

> **comment**: `string`

Defined in: [src/types/rate.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/rate.ts#L17)

A comment provided by the user about the technician.

***

### date

> **date**: `string`

Defined in: [src/types/rate.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/rate.ts#L16)

The date when the rate was given, in ISO 8601 format.

***

### score

> **score**: `number`

Defined in: [src/types/rate.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/rate.ts#L18)

The score given by the user, typically on a predefined scale (e.g., 1 to 5).

***

### technician

> **technician**: [`TechnicianInfo`](../wiki/types.technician.TypeAlias.TechnicianInfo)

Defined in: [src/types/rate.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/rate.ts#L14)

Information about the technician being rated.

***

### user

> **user**: [`UserInfo`](../wiki/types.user.TypeAlias.UserInfo)

Defined in: [src/types/rate.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/rate.ts#L15)

Information about the user who is giving the rate.
