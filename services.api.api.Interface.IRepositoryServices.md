[Technical Downtime Manager --Frontend](../wiki/modules) / [services/api/api](../wiki/services.api.api) / IRepositoryServices

# Interface: IRepositoryServices\<TKey, TCreate, TUpdate, TGet\>

Defined in: [src/services/api/api.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/api/api.ts#L21)

## Type Parameters

• **TKey**

• **TCreate**

• **TUpdate**

• **TGet**

## Properties

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`\>\>

Defined in: [src/services/api/api.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/api/api.ts#L22)

#### Parameters

##### data

`TCreate`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`\>\>

***

### delete()

> **delete**: (`key`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`void`\>\>

Defined in: [src/services/api/api.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/api/api.ts#L26)

#### Parameters

##### key

`TKey`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`void`\>\>

***

### getAll()

> **getAll**: () => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`[]\>\>

Defined in: [src/services/api/api.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/api/api.ts#L23)

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`[]\>\>

***

### getById()

> **getById**: (`key`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`\>\>

Defined in: [src/services/api/api.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/api/api.ts#L24)

#### Parameters

##### key

`TKey`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`\>\>

***

### update()

> **update**: (`key`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`\>\>

Defined in: [src/services/api/api.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/api/api.ts#L25)

#### Parameters

##### key

`TKey`

##### data

`TUpdate`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`TGet`\>\>
