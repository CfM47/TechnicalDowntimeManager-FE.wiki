[Technical Downtime Manager --Frontend](../wiki/modules) / [components/ui/form](../wiki/components.ui.form) / Form

# Function: Form()

> **Form**\<`TFieldValues`, `TContext`, `TTransformedValues`\>(`props`): `Element`

Defined in: [src/components/ui/form.tsx:19](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/components/ui/form.tsx#L19)

A provider component that propagates the `useForm` methods to all children components via [React Context](https://reactjs.org/docs/context.html) API. To be used with useFormContext.

## Type Parameters

• **TFieldValues** *extends* `FieldValues`

• **TContext** = `any`

• **TTransformedValues** *extends* `undefined` \| `FieldValues` = `undefined`

## Parameters

### props

`FormProviderProps`\<`TFieldValues`, `TContext`, `TTransformedValues`\>

all useForm methods

## Returns

`Element`

## Remarks

[API](https://react-hook-form.com/docs/useformcontext) • [Demo](https://codesandbox.io/s/react-hook-form-v7-form-context-ytudi)

## Example

```tsx
function App() {
  const methods = useForm();
  const onSubmit = data => console.log(data);

  return (
    <FormProvider {...methods} >
      <form onSubmit={methods.handleSubmit(onSubmit)}>
        <NestedInput />
        <input type="submit" />
      </form>
    </FormProvider>
  );
}

 function NestedInput() {
  const { register } = useFormContext(); // retrieve all hook methods
  return <input {...register("test")} />;
}
```
