[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/lastYearDowntimes](../wiki/components.pages.lastYearDowntimes) / LastYearDowntimesPage

# Function: LastYearDowntimesPage()

> **LastYearDowntimesPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/lastYearDowntimes/index.tsx:37](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/lastYearDowntimes/index.tsx#L37)

DowntimesPage component fetches and displays a list of downtimes.

## Parameters

### props

`LastYearDowntimesPageProps`

The properties for the LastYearDowntimesPage component.

## Returns

`Promise`\<`Element`\>

The rendered LastYearDowntimesPage component.

## Example

```ts
<LastYearDowntimesPageage query={{ page: 1, size: 10 }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the downtime data in a table format.
