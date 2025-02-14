[Technical Downtime Manager --Frontend](../wiki/modules) / [app/reports/deptTransferHistory/page](../wiki/app.reports.deptTransferHistory.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/reports/deptTransferHistory/page.tsx:14](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/reports/deptTransferHistory/page.tsx#L14)

DeptTransferhistoryPage component.

This is an asynchronous function that retrieves search parameters and renders the TransferHistoryPage component with the retrieved query.

## Parameters

### props

The properties object.

#### searchParams?

`Promise`\<`Pick`\<[`TransferQuery`](../wiki/types.transfer.TypeAlias.TransferQuery), `"id_receiver_dep"` \| `"page"` \| `"size"`\>\>

A promise that resolves to a TransferQuery object containing the search parameters.

## Returns

`Promise`\<`Element`\>

A JSX element that renders the TransferPage component with the provided query.
