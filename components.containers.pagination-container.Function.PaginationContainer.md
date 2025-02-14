[Technical Downtime Manager --Frontend](../wiki/modules) / [components/containers/pagination-container](../wiki/components.containers.pagination-container) / PaginationContainer

# Function: PaginationContainer()

> **PaginationContainer**(`props`): `Element`

Defined in: [src/components/containers/pagination-container/index.tsx:41](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/containers/pagination-container/index.tsx#L41)

PaginationContainer component provides pagination functionality for its children components.
It uses the `useFilters` hook to manage pagination state and updates the current page.

## Parameters

### props

`PaginationContainerProps`

The props for the PaginationContainer component.

## Returns

`Element`

The rendered PaginationContainer component.

## Example

```ts
<PaginationContainer>
  <YourComponent />
</PaginationContainer>
```
