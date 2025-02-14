[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/transfers](../wiki/components.pages.transfers) / TransfersPage

# Function: TransfersPage()

> **TransfersPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/transfers/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/transfers/index.tsx#L36)

TransfersPage component fetches and displays a list of transfers.

## Parameters

### props

`TransfersPageProps`

The properties for the TransfersPage component.

## Returns

`Promise`\<`Element`\>

The rendered TransfersPage component.

## Example

```ts
<TransfersPage query={{ status: 'Pending' }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the transfer data in a table format.
