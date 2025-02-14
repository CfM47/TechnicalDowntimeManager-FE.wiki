[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/rate](../wiki/components.pages.rate) / RatePage

# Function: RatePage()

> **RatePage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/rate/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/rate/index.tsx#L36)

RatePage component fetches and displays a list of rates.

## Parameters

### props

`RatePageProps`

The properties for the RatePage component.

## Returns

`Promise`\<`Element`\>

The rendered RatePage component.

## Example

```ts
<RatePage query={{ evaluator: 'John Doe' }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the rate data in a table format.
