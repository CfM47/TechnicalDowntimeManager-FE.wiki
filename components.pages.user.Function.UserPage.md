[Technical Downtime Manager --Frontend](../wiki/modules) / [components/pages/user](../wiki/components.pages.user) / UserPage

# Function: UserPage()

> **UserPage**(`props`): `Promise`\<`Element`\>

Defined in: [src/components/pages/user/index.tsx:36](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/pages/user/index.tsx#L36)

UserPage component fetches and displays a list of users.

## Parameters

### props

`UserPageProps`

The properties for the UserPage component.

## Returns

`Promise`\<`Element`\>

The rendered UserPage component.

## Example

```ts
<UserPage query={{ role: 'Administrator' }} />
```

## Remarks

This component is wrapped in a PrivateRouteContainer to ensure that only authorized users can access it.
It uses the EntityPage component to display the user data in a table format.
