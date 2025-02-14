[Technical Downtime Manager --Frontend](../wiki/modules) / [app/reports/techniciansPerformance/page](../wiki/app.reports.techniciansPerformance.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/reports/techniciansPerformance/page.tsx:14](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/reports/techniciansPerformance/page.tsx#L14)

Page component for displaying the Technicians Performance page.

## Parameters

### props

The properties for the Page component.

#### searchParams?

`Promise`\<[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)\>

Optional search parameters for pagination.

## Returns

`Promise`\<`Element`\>

The rendered Technicians Performance page component.

## Example

```ts
<Page searchParams={fetchSearchParams()} />
```
