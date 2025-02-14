[Technical Downtime Manager --Frontend](../wiki/modules) / [types/maitenance](../wiki/types.maitenance) / Maintenance

# Interface: Maintenance

Defined in: [src/types/maitenance.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L16)

Represents a maintenance record.

 Maintenance

## Properties

### cost

> **cost**: `number`

Defined in: [src/types/maitenance.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L21)

The cost of the maintenance.

***

### date

> **date**: `string`

Defined in: [src/types/maitenance.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L19)

The date when the maintenance was performed.

***

### equipment

> **equipment**: [`EquipmentInfo`](../wiki/types.equipment.TypeAlias.EquipmentInfo)

Defined in: [src/types/maitenance.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L18)

Information about the equipment being maintained.

***

### technician

> **technician**: [`TechnicianInfo`](../wiki/types.technician.TypeAlias.TechnicianInfo)

Defined in: [src/types/maitenance.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L17)

Information about the technician performing the maintenance.

***

### type

> **type**: `string`

Defined in: [src/types/maitenance.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/types/maitenance.ts#L20)

The type of maintenance performed.
