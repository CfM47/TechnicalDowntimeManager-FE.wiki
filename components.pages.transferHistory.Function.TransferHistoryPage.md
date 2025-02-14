[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/transferHistory](../wiki/components.pages.transferHistory) / TransferHistoryPage

# Function: TransferHistoryPage()

> **TransferHistoryPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/transferHistory/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/transferHistory/index.tsx#L36)

Asynchronous component that renders the Transfer History Page.

This page displays a paginated table of transfer records, including information
about the sender, origin department, destination department, receiver, and date.
The data is fetched from the TransferServices API, and filters can be applied.

## Parameters

### props

`TransferHistoryPage`

The properties for the TransferHistoryPage component.

## Returns

`Promise`\<`Element`\>

The rendered Transfer History Page component.
