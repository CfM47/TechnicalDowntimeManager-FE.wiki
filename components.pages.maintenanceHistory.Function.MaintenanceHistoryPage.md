[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/maintenanceHistory](../wiki/components.pages.maintenanceHistory) / MaintenanceHistoryPage

# Function: MaintenanceHistoryPage()

> **MaintenanceHistoryPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/maintenanceHistory/index.tsx:37](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/maintenanceHistory/index.tsx#L37)

MaintenancesHistoryPage component fetches and displays a list of maintenances of a given equipment.

## Parameters

### props

`MaintenancesHistoryPage`

The properties for the MaintenancesHistoryPage component.

## Returns

`Promise`\<`Element`\>

The rendered MaintenancesHistoryPage component.

## Example

```ts
<MaintenancesHistoryPage query={{page:1, size: 10}} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the maintenance data in a table format.
