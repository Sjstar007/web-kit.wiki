
## Headless Table

WebKit's headless table feature enables developers to create high-performance tables effortlessly. It minimizes re-rendering, ensuring smooth user experiences. The feature promotes accessibility, complying with standards and facilitating compatibility with assistive technologies. Its structure simplifies table of contents creation.

### Usage

- Table
  - config
    - tableConfig.js
  - accessors
    - accessors.js
  - index.js
  - HeadlessTable.js

### Table Config

Table config contains array of objetc that contain id, titleAccessor, accessor and accessorsicon.

```javascript
const tableConfig = [
    {
        id: "name",
        titleAccessor: "Name",
        accessor: 'name,
        accessorIcon: "₹",
    },
    {
        id: "email",
        titleAccessor: emailTitleAccessor,
        accessor: emailAccessor,
        accessorIcon: "₹",
    },
]
```

id: id is unique property for your table cell.

titleAccessor: Basically it contain string formated table header, ass per requirement we can create title accessors as shown below, that will help you to create custom title accessors

accessor: Accessors let you access table data from table. You can just pass a string ( key that present in table row data) to access the value of that key or create a custom accessor as shown below. you will get data and generic props in that custom accessor

```jsx
const EmailAccessor = ({ data, genericProps, index }) => {
  return <>// your code goes here</>;
};

export default EmailAccessor;
```

accessorIcon: Here you can pass any icon symbol for adding prefix to you table cell

### Table Row data

This contain table row infomation in a array of object format here is Example-

```javascript
const tableRowData = [
  {
    name: "Jhon",
    email: "jhon@example.com",
  },
  {
    name: "lator",
    email: "lator@example.com",
  },
];
```

### Table Generic props

Generic props can be anything that can pass through Headless Table to access parent components props, function and ref etc.

### How to import

```jsx
import { HeadlessTable } from "template-web-kit";

<HeadlessTable
  tableConfig={configFile}
  tableRowData={tableData}
  tableStriped={boolean}
  tableHover={boolean}
  tableClass={styleObject}
  genericProps={genericProps}
  loading={boolean}
/>;

// Your code here...
```