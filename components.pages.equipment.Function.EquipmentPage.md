[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/equipment](../wiki/components.pages.equipment) / EquipmentPage

# Function: EquipmentPage()

> **EquipmentPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/equipment/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/equipment/index.tsx#L36)

EquipmentPage component fetches and displays a list of equipment.

## Parameters

### props

`EquipmentPageProps`

The properties for the EquipmentPage component.

## Returns

`Promise`\<`Element`\>

The rendered EquipmentPage component.

## Example

```ts
<EquipmentPage query={{ type: 'Laptop' }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the equipment data in a table format.
