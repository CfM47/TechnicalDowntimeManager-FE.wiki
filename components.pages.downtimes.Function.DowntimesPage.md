[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/downtimes](../wiki/components.pages.downtimes) / DowntimesPage

# Function: DowntimesPage()

> **DowntimesPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/downtimes/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/downtimes/index.tsx#L36)

DowntimesPage component fetches and displays a list of downtimes.

## Parameters

### props

`DowntimesPageProps`

The properties for the DowntimesPage component.

## Returns

`Promise`\<`Element`\>

The rendered DowntimesPage component.

## Example

```ts
<DowntimesPage query={{ status: 'active' }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the downtime data in a table format.
