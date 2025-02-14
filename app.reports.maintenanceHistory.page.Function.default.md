[Technical Downtime Manager --Frontend](../wiki/modules) / [app/reports/maintenanceHistory/page](../wiki/app.reports.maintenanceHistory.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/reports/maintenanceHistory/page.tsx:14](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/reports/maintenanceHistory/page.tsx#L14)

MaintenancehistoryPage component.

This is an asynchronous function that retrieves search parameters and renders the MaintenanceHistoryPage component with the retrieved query.

## Parameters

### props

The properties object.

#### searchParams?

`Promise`\<`Pick`\<[`MaintenanceQuery`](../wiki/types.maitenance.Interface.MaintenanceQuery), `"id_equipment"` \| `"page"` \| `"size"`\>\>

A promise that resolves to a MaintenanceQuery object containing the search parameters.

## Returns

`Promise`\<`Element`\>

A JSX element that renders the MaintenancesPage component with the provided query.
