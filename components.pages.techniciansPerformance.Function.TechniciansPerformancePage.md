[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/techniciansPerformance](../wiki/components.pages.techniciansPerformance) / TechniciansPerformancePage

# Function: TechniciansPerformancePage()

> **TechniciansPerformancePage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/techniciansPerformance/index.tsx:37](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/techniciansPerformance/index.tsx#L37)

TechniciansPerformancePage component fetches and displays a list of technicians' performance.

## Parameters

### props

`TechniciansPerformancePageProps`

The properties for the TechniciansPerformancePage component.

## Returns

`Promise`\<`Element`\>

The rendered TechniciansPerformancePage component.

## Example

```ts
<TechniciansPerformancePage query={{ page: 1, size: 10 }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the technicians' performance data in a table format.
