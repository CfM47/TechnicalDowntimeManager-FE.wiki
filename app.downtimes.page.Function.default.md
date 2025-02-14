[Technical Downtime Manager --Frontend](../wiki/modules) / [app/downtimes/page](../wiki/app.downtimes.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/downtimes/page.tsx:11](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/downtimes/page.tsx#L11)

Asynchronous component that fetches downtime query parameters and renders the DowntimesPage component.

## Parameters

### props

The properties object.

#### searchParams?

`Promise`\<[`DowntimeQuery`](../wiki/types.downtime.Interface.DowntimeQuery)\>

A promise that resolves to a DowntimeQuery object containing search parameters.

## Returns

`Promise`\<`Element`\>

A JSX element representing the DowntimesPage component with the provided query parameters.
