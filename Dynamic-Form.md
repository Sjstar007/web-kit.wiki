
## Dynamic Form

A cutting-edge structure has been developed for dynamic forms, boasting a remarkable 10x speed advantage over basic forms and other third-party libraries. By optimizing render processes, this structure enables the creation of lightning-fast forms. Field-specific changes trigger targeted re-renders, resulting in unmatched speed and efficiency.

### Usage

- Form
  - constants
    - constant.js
  - formfields
    - fields.js
  - helper
    - fieldskey.js
    - initialvalues.js
    - dependencies.js
    - helper.js
  - util
    - validationSchema.js
  - index.js
  - Form.js

### constants

constants just simplify to storing keys of form so that form can get same key from fields keys, initial values, dependancy

- Note - Keys shoud be same for a fields for getting field, to access the state of that field and also for structure.

```javascript
export const FIRST_NAME = "firstName";
export const LAST_NAME = "lastName";
export const EMAIL_ID = "email";
export const TITLE = "title";
export const DESCRIPTION = "description";

export const BASIC_INFO_CONTAINER = "basic_info_container";
```

### Loyout for form design

Layout help you out to create form structure as per your design, this layout structure comes with object and arrays.
object measn we are creating a container or wrappre of a form,
array shows fields. In five Example we BASIC_INFO_CONTAINER will wrap the fields added in it's value, and array will place fields accordingly

```javascript
export const formLayout = [
  {
    [BASIC_INFO_CONTAINER]: [
      [FIRST_NAME, LAST_NAME],
      [EMAIL_ID, TITLE],
      [DESCRIPTION],
    ],
  },
];
```

### Fields Key

fields key will import from constants as we have mentioned on above key should be same for fields in every aspects.

- Note: create these fields components in formfields folder import from that folder.

```javascript
export const fieldsKey = {
  [FIRST_NAME]: FirstNameField,
  [LAST_NAME]: LastNameField,
  [EMAIL_ID]: EmailIdField,
  [TITLE]: TitleField,
  [DESCRIPTION]: DescriptionField,

  [BASIC_INFO_CONTAINER]: ({ children }) => (
    <ContainerWrapper title="Basic User Info">{children}</ContainerWrapper>
  ),
};
```

### Initial Values

In This exmple will show how we can give initital values to form fields by using there keys.

```javascript
export const initiakKeys = {
  [FIRST_NAME]: "John",
  [LAST_NAME]: "Smith",
  [EMAIL_ID]: "John@example.com",
  [TITLE]: "title goes here",
  [DESCRIPTION]: "Description...",
};
```

### Form Fields

create custom form fields where you can access generic props comming from parent components or from outside of form it can be a function , state and ref etc.

- Note: Here you're getting email, lastName cause in example we add this to fields value in dependancy.

```javascript
import { InputWithLabel } from 'template-web-kit';

const FirstNameField = ({firstName, email, lastName, setValue, genericProps, error}) => {
    const { state, ref, func } = genericProps;

    return (
        <>
            <InputWithLabel
                value={firstName}
                onChange={() => setValue(prev => ...prev,firstName: e.target.value)}
            />
            <p>{error}</p>
        </>
    )
}
```

### Validation Schema

Here in validation schema you can add validaion for your form. will have to use Yup for schema validation.

```javascript
import * as Yup from "yup";

export const validationSchema = Yup.object().shape({
  firstName: Yup.string()
    .min(3, "Min. character limit 3")
    .max(200, "Too Long!")
    .required("Required"),

  email: Yup.string().email("Invalid email").required("Required"),
});
```

### Dependencies
Dependencies we use when there are interdependent fields. in abouve example we can access lastName and email in firstName field with the help of dependecies array.
```javascript
export const dependecies = {
  [FACTORY_NAME]: [LAST_NAME, EMAIL_ID],
};

```

```jsx
import { Form } from "template-web-kit";
<Form
  fields={formFields}
  initialValues={initialValues}
  layout={layout}
  genericProps={genericProps}
  children={children}
  validationSchema={validationSchema}
  dependencies={dependencies}
/>;
// Your code here...
```