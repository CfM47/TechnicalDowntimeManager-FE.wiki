[Technical Downtime Manager --Frontend](../wiki/modules) / [app/maintenances/page](../wiki/app.maintenances.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/maintenances/page.tsx:14](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/maintenances/page.tsx#L14)

TrasladosPage component.

This is an asynchronous function that retrieves search parameters and renders the MaintenancesPage component with the retrieved query.

## Parameters

### props

The properties object.

#### searchParams?

`Promise`\<[`MaintenanceQuery`](../wiki/types.maitenance.Interface.MaintenanceQuery)\>

A promise that resolves to a MaintenanceQuery object containing the search parameters.

## Returns

`Promise`\<`Element`\>

A JSX element that renders the MaintenancesPage component with the provided query.
