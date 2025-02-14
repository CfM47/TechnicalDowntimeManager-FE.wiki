[Technical Downtime Manager --Frontend](../wiki/modules) / [types/downtime](../wiki/types.downtime) / Downtime

# Interface: Downtime

Defined in: [src/types/downtime.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L10)

Represents a downtime event in the system.

## Properties

### cause

> **cause**: `string`

Defined in: [src/types/downtime.ts:45](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L45)

The cause of the downtime.

***

### date

> **date**: `string`

Defined in: [src/types/downtime.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L30)

The date when the downtime occurred.
Format: YYYY-MM-DD

***

### dep\_receiver

> **dep\_receiver**: [`Department`](../wiki/types.department.Interface.Department)

Defined in: [src/types/downtime.ts:35](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L35)

The department of the receiver.

***

### equipment

> **equipment**: [`EquipmentInfo`](../wiki/types.equipment.TypeAlias.EquipmentInfo)

Defined in: [src/types/downtime.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L24)

Information about the equipment involved in the downtime.

***

### receiver

> **receiver**: [`UserInfo`](../wiki/types.user.TypeAlias.UserInfo)

Defined in: [src/types/downtime.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L19)

Information about the user who received the downtime report.

***

### sender

> **sender**: [`UserInfo`](../wiki/types.user.TypeAlias.UserInfo)

Defined in: [src/types/downtime.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L14)

Information about the user who reported the downtime.

***

### status

> **status**: `string`

Defined in: [src/types/downtime.ts:40](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/downtime.ts#L40)

The current status of the downtime.
