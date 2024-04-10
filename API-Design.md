# Accounting Software API

This API provides endpoints to manage financial transactions, track expenses, generate financial reports, and more for an accounting software.

## Authentication

- **Signup**: `POST /auth/signup/`
- **Login**: `POST /auth/login/`
- **Logout**: `POST /auth/logout/`

### `POST /auth/signup/` Response
``` json
{
"user _id": 1,
"username": "john_doe"
"email": "john@example.com"
"user_type": "regular",
"message": "User signed up successfully"
} 
```


### `POST /auth/login/` Response
``` json
{
"user_id": 1,
"username": "john_doe"
"email": "john@example.com"
"user_ type": "regular"
"access_token": "ey]hbGci0iJIUzI1NiIsIn5cCI6IkpXVCJ9.eyJ1c2VyX21kIjoxLCJ1c2VybmFtZ"
"message": "Login successful"
}
```



## User Profile

- **Retrieve User Profile**: `GET /profile/`
- **Update User Profile**: `PUT /profile/`

### `GET /profile/` response
``` json
{
  "user_id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "country": "USA",
  "address": "123 Main St",
  "zipcode": "90001",
  "phone": "123-456-7890",
  "message": "User profile retrieved successfully"
}
```

## Invoicing

- **List All Invoices**: `GET /invoices/`
- **Create New Invoice**: `POST /invoices/`
- **Retrieve Invoice Details**: `GET /invoices/{invoice_id}/`
- **Update Invoice Details**: `PUT /invoices/{invoice_id}/`
- **Delete Invoice**: `DELETE /invoices/{invoice_id}/`

### `GET /invoices/` response
``` json
[
{
"invoice_id": 1,
"client_id": 1,
"invoice _date": "2024-03-28"
"amount": 150.00,
"status": "paid"
},
{
"invoice_id": 2,
"client _id": 2,
"invoice_date": "2024-03-29"
"amount": 200.00,
"status": "unpaid"
}
]
```

### `POST /invoices/` response
``` json
[
{
"invoice_id": 3,
"client_id": 3,
"invoice _date": "2024-03-28"
"amount": 150.00,
"message": "Invoice created successfully"
}
]
```

### `GET /invoices/{invoice_id}/` response
``` json
{
  "invoice_id": 3,
  "client_id": 3,
  "invoice_date": "2024-03-30",
  "amount": 300.00,
  "status": "unpaid"
}
```


## Expense Tracking

- **List All Expenses**: `GET /expenses/`
- **Create New Expense**: `POST /expenses/`
- **Retrieve Expense Details**: `GET /expenses/{expense_id}/`
- **Update Expense Details**: `PUT /expenses/{expense_id}/`
- **Delete Expense**: `DELETE /expenses/{expense_id}/`

### `GET /expenses/` response
``` json
[
  {
    "expense_id": 1,
    "vendor_id": 1,
    "expense_date": "2024-03-28",
    "amount": 50.00,
    "category": "Office Supplies"
  },
  {
    "expense_id": 2,
    "vendor_id": 2,
    "expense_date": "2024-03-29",
    "amount": 100.00,
    "category": "Utilities"
  }
]
```

### `POST /expenses/` response
``` json
{
  "expense_id": 3,
  "message": "Expense created successfully"
}
```

### `GET /expenses/{expense_id}/` response
``` json
{
  "expense_id": 3,
  "vendor_id": 3,
  "expense_date": "2024-03-30",
  "amount": 75.00,
  "category": "Travel"
}
```

## Financial Reports

- **Generate Financial Reports**: `GET /reports/`

### `GET /reports/` response
``` json
{
  "message": "Financial reports generated successfully"
}
```


## Payments

- **List All Payments**: `GET /payments/`
- **Record a Payment**: `POST /payments/`
- **Retrieve Payment Details**: `GET /payments/{payment_id}/`
- **Update Payment Details**: `PUT /payments/{payment_id}/`
- **Delete Payment**: `DELETE /payments/{payment_id}/`

### `GET /payments/` response
``` json
[
  {
    "payment_id": 1,
    "client_id": 1,
    "payment_date": "2024-03-28",
    "amount": 100.00,
    "method": "credit_card"
  },
  {
    "payment_id": 2,
    "client_id": 2,
    "payment_date": "2024-03-29",
    "amount": 150.00,
    "method": "bank_transfer"
  }
]
```

### `POST /payments/` response
``` json
{
  "payment_id": 3,
  "message": "Payment recorded successfully"
}
```

### `GET /payments/{payment_id}/` response
``` json
{
  "payment_id": 3,
  "client_id": 3,
  "payment_date": "2024-03-30",
  "amount": 200.00,
  "method": "cash"
}
```

## Clients/Customers

- **List All Clients**: `GET /clients/`
- **Create New Client**: `POST /clients/`
- **Retrieve Client Details**: `GET /clients/{client_id}/`
- **Update Client Details**: `PUT /clients/{client_id}/`
- **Delete Client**: `DELETE /clients/{client_id}/`

### `GET /clients/` response
``` json
[
  {
    "client_id": 1,
    "name": "Client A",
    "email": "clientA@example.com",
    "phone": "123-456-7890"
  },
  {
    "client_id": 2,
    "name": "Client B",
    "email": "clientB@example.com",
    "phone": "123-456-7890"
  }
]
```

### `POST /clients/` response
``` json
{
  "client_id": 3,
  "message": "Client created successfully"
}
```

### `GET /clients/{client_id}/` response
``` json
{
  "client_id": 3,
  "name": "Client C",
  "email": "clientC@example.com",
  "phone": "123-456-7890"
}
```

## Vendors/Suppliers

- **List All Vendors**: `GET /vendors/`
- **Create New Vendor**: `POST /vendors/`
- **Retrieve Vendor Details**: `GET /vendors/{vendor_id}/`
- **Update Vendor Details**: `PUT /vendors/{vendor_id}/`
- **Delete Vendor**: `DELETE /vendors/{vendor_id}/`

### `GET /vendors/` response
``` json
[
  {
    "vendor_id": 1,
    "name": "Vendor A",
    "email": "vendorA@example.com",
    "phone": "123-456-7890"
  },
  {
    "vendor_id": 2,
    "name": "Vendor B",
    "email": "vendorB@example.com",
    "phone": "123-456-7890"
  }
]
```

### `POST /vendors/` response
``` json
{
  "vendor_id": 3,
  "message": "Vendor created successfully"
}
```

### `GET /vendors/{vendor_id}/` response
``` json
{
  "vendor_id": 3,
  "name": "Vendor C",
  "email": "vendorC@example.com",
  "phone": "123-456-7890"
}
```
