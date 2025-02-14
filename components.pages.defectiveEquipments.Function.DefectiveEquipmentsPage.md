[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/defectiveEquipments](../wiki/components.pages.defectiveEquipments) / DefectiveEquipmentsPage

# Function: DefectiveEquipmentsPage()

> **DefectiveEquipmentsPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/defectiveEquipments/index.tsx:37](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/defectiveEquipments/index.tsx#L37)

DefectiveEquipmentsPage component fetches and displays the list of equipment that had more than three maintenances last year

## Parameters

### props

`DefectiveEquipmentsPageProps`

The properties for the DefectiveEquipmentsPage component.

## Returns

`Promise`\<`Element`\>

The rendered DefectiveEquipmentsPage component.

## Example

```ts
<DefectiveEquipmentsPage query={{ page: 1 size: 10s }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the equipment data in a table format.
