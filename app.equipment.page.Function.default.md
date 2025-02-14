[Technical Downtime Manager --Frontend](../wiki/modules) / [app/equipment/page](../wiki/app.equipment.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/equipment/page.tsx:11](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/equipment/page.tsx#L11)

EquiposPage component fetches the search parameters asynchronously and renders the EquipmentPage component.

## Parameters

### props

The properties object.

#### searchParams?

`Promise`\<[`EquipmentQuery`](../wiki/types.equipment.Interface.EquipmentQuery)\>

A promise that resolves to the search parameters for the equipment query.

## Returns

`Promise`\<`Element`\>

The rendered EquipmentPage component with the provided query.
