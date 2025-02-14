[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/user](../wiki/services.features.user) / UserServices

# Variable: UserServices

> `const` **UserServices**: `object`

Defined in: [src/services/features/user.ts:9](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/user.ts#L9)

This service is responsible for handling all the requests related to the user feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new user record.

#### Parameters

##### data

`any`

The user data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The user data created.

### delete()

> **delete**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a user record by its ID.

#### Parameters

##### id

`string`

The user ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The deleted user data.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all user records.

#### Parameters

##### query?

[`UserQuery`](../wiki/types.user.Interface.UserQuery)

The user query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All user records.

### getById()

> **getById**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a user record by its ID.

#### Parameters

##### id

`string`

The user ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The user record.

### update()

> **update**: (`id`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a user record by its ID.

#### Parameters

##### id

`string`

The user ID.

##### data

`any`

The user data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The updated user data.
