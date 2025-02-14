[Technical Downtime Manager --Frontend](../wiki/modules) / [app/user/page](../wiki/app.user.page) / default

# Function: default()

> **default**(`props`): `Promise`\<`Element`\>

Defined in: [src/app/user/page.tsx:12](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/app/user/page.tsx#L12)

The `UsuariosPage` component is an asynchronous function that retrieves user query parameters
and renders the `UserPage` component with the retrieved query.

## Parameters

### props

The properties object.

#### searchParams?

`Promise`\<[`UserQuery`](../wiki/types.user.Interface.UserQuery)\>

A promise that resolves to the user query parameters.

## Returns

`Promise`\<`Element`\>

A JSX element that renders the `UserPage` component with the provided query parameters.
