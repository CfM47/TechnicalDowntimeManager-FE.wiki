[Technical Downtime Manager --Frontend](../wiki/modules) / [types/transfer](../wiki/types.transfer) / Transfer

# Interface: Transfer

Defined in: [src/types/transfer.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L19)

Represents a transfer of equipment from one user to another.

 Transfer

## Properties

### date

> **date**: `string`

Defined in: [src/types/transfer.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L23)

The date when the transfer takes place.

***

### equipment

> **equipment**: [`EquipmentInfo`](../wiki/types.equipment.TypeAlias.EquipmentInfo)

Defined in: [src/types/transfer.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L22)

Information about the equipment being transferred.

***

### origin\_dep

> **origin\_dep**: [`Department`](../wiki/types.department.Interface.Department)

Defined in: [src/types/transfer.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L24)

The department from which the equipment is being sent.

***

### receiver

> **receiver**: [`UserInfo`](../wiki/types.user.TypeAlias.UserInfo)

Defined in: [src/types/transfer.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L21)

Information about the user receiving the equipment.

***

### receiver\_dep

> **receiver\_dep**: [`Department`](../wiki/types.department.Interface.Department)

Defined in: [src/types/transfer.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L25)

The department to which the equipment is being sent.

***

### sender

> **sender**: [`UserInfo`](../wiki/types.user.TypeAlias.UserInfo)

Defined in: [src/types/transfer.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L20)

Information about the user sending the equipment.

***

### status

> **status**: `string`

Defined in: [src/types/transfer.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/transfer.ts#L26)

The current status of the transfer.
