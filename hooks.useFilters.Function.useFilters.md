[Technical Downtime Manager --Frontend](../wiki/modules) / [hooks/useFilters](../wiki/hooks.useFilters) / useFilters

# Function: useFilters()

> **useFilters**\<`TQuery`\>(`props`): `UseFilterReturn`\<`TQuery`\>

Defined in: [src/hooks/useFilters.tsx:60](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/hooks/useFilters.tsx#L60)

Custom hook to manage query parameters for filtering.

## Type Parameters

• **TQuery** *extends* [`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams)

The type of the query parameters.

## Parameters

### props

`UseFiltersProps`\<`TQuery`\>

The properties for the hook.

## Returns

`UseFilterReturn`\<`TQuery`\>

An object containing the current query, functions to update filter values, and apply filters.
