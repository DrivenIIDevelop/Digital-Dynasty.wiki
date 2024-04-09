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

## Invoicing

- **List All Invoices**: `GET /invoices/`
- **Create New Invoice**: `POST /invoices/`
- **Retrieve Invoice Details**: `GET /invoices/{invoice_id}/`
- **Update Invoice Details**: `PUT /invoices/{invoice_id}/`
- **Delete Invoice**: `DELETE /invoices/{invoice_id}/`

### `GET /invoices/` response
``` json
[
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
"invoice_id": 3,
"client_id": 3,
"invoice _date": "2024-03-28"
"amount": 150.00,
"message": "Invoice created successfully"
}
]
```

## Expense Tracking

- **List All Expenses**: `GET /expenses/`
- **Create New Expense**: `POST /expenses/`
- **Retrieve Expense Details**: `GET /expenses/{expense_id}/`
- **Update Expense Details**: `PUT /expenses/{expense_id}/`
- **Delete Expense**: `DELETE /expenses/{expense_id}/`

## Financial Reports

- **Generate Financial Reports**: `GET /reports/`

## Payments

- **List All Payments**: `GET /payments/`
- **Record a Payment**: `POST /payments/`
- **Retrieve Payment Details**: `GET /payments/{payment_id}/`
- **Update Payment Details**: `PUT /payments/{payment_id}/`
- **Delete Payment**: `DELETE /payments/{payment_id}/`

## Clients/Customers

- **List All Clients**: `GET /clients/`
- **Create New Client**: `POST /clients/`
- **Retrieve Client Details**: `GET /clients/{client_id}/`
- **Update Client Details**: `PUT /clients/{client_id}/`
- **Delete Client**: `DELETE /clients/{client_id}/`

## Vendors/Suppliers

- **List All Vendors**: `GET /vendors/`
- **Create New Vendor**: `POST /vendors/`
- **Retrieve Vendor Details**: `GET /vendors/{vendor_id}/`
- **Update Vendor Details**: `PUT /vendors/{vendor_id}/`
- **Delete Vendor**: `DELETE /vendors/{vendor_id}/`

