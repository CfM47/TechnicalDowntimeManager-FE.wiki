[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/maintenances](../wiki/components.pages.maintenances) / MaintenancesPage

# Function: MaintenancesPage()

> **MaintenancesPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/maintenances/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/maintenances/index.tsx#L36)

MaintenancesPage component fetches and displays a list of maintenances.

## Parameters

### props

`MaintenancesPageProps`

The properties for the MaintenancesPage component.

## Returns

`Promise`\<`Element`\>

The rendered MaintenancesPage component.

## Example

```ts
<MaintenancesPage query={{ technician: 'John Doe' }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the maintenance data in a table format.
