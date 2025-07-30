# 📘 API Documentation - Digital Banking Portal

## Introduction

The **Banking Portal API** allows users to perform various banking operations, including managing accounts, fund transfers, and transactions. This document provides details on each API endpoint, its request parameters, response structure, and authentication requirements. It also includes information on error handling and status codes.

---

## 🔐 Authentication

* All endpoints require **Bearer Token Authentication**.
* Include your token in the `Authorization` header like so:

  ```http
  Authorization: Bearer <JWT_TOKEN>
  ```

## 🌐 Base URL

```
http://localhost:8180
```

---

## 📂 1. Account Endpoints

### 1.1 Check PIN Created

* **Endpoint:** `/api/account/pin/check`
* **Method:** `GET`
* **Authorization:** Bearer Token
* **Description:** Checks if a PIN has been created for the user's account.

#### ✅ Response

```text
PIN has been created for this account
OR
PIN has not been created for this account
```

#### 🔁 Status Codes

* `200 OK`: Successfully retrieved PIN status.
* `401 Unauthorized`: Invalid or missing token.

---

### 1.2 Create PIN

* **Endpoint:** `/api/account/pin/create`
* **Method:** `POST`
* **Authorization:** Bearer Token

#### 📥 Request Body

```json
{
  "pin": "1234",
  "password": "secretpassword1"
}
```

#### ✅ Response

```json
{
  "hasPIN": true,
  "msg": "PIN created successfully"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 1.3 Update PIN

* **Endpoint:** `/api/account/pin/update`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "accountNumber": "236480",
  "oldPin": "4321",
  "newPin": "1234",
  "password": "secretpassword1"
}
```

#### ✅ Response

```json
{
  "hasPIN": false,
  "msg": "PIN updated successfully"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 1.4 Withdraw

* **Endpoint:** `/api/account/withdraw`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "amount": 10.0,
  "pin": "4321"
}
```

#### ✅ Response

```json
{
  "msg": "Cash withdrawn successfully"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 1.5 Deposit

* **Endpoint:** `/api/account/deposit`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "amount": 100.0,
  "pin": "4321"
}
```

#### ✅ Response

```json
{
  "msg": "Cash deposited successfully"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 1.6 Fund Transfer

* **Endpoint:** `/api/account/fund-transfer`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "amount": 10.0,
  "pin": "4321",
  "targetAccountNumber": "556704"
}
```

#### ✅ Response

```json
{
  "msg": "Fund transferred successfully"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 1.7 Transactions

* **Endpoint:** `/api/account/transactions`
* **Method:** `GET`
* **Authorization:** Bearer Token

#### ✅ Response

Returns a list of transaction objects.

#### 🔁 Status Codes

* `200 OK`, `401 Unauthorized`

---

### 1.8 Account Details

* **Endpoint:** `/api/dashboard/account`
* **Method:** `GET`

#### ✅ Response

Returns an account details object.

#### 🔁 Status Codes

* `200 OK`, `401 Unauthorized`, `404 Not Found`

---

## 👤 2. User Endpoints

### 2.1 Register User

* **Endpoint:** `/api/users/register`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "name": "Abhishek a",
  "password": "secretpassword2",
  "email": "jonoe@gmail.com",
  "countryCode": "US",
  "phone_number": "134566690",
  "address": "123 Main Street"
}
```

#### ✅ Response

Returns full account details with IFSC, branch, account type.

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `404 Not Found`

---

### 2.2 Get User Details

* **Endpoint:** `/api/dashboard/user`
* **Method:** `GET`
* **Authorization:** Bearer Token

#### ✅ Response

Returns user details.

#### 🔁 Status Codes

* `200 OK`, `401 Unauthorized`, `404 Not Found`

---

### 2.3 Login

* **Endpoint:** `/api/users/login`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "accountNumber": "236480",
  "password": "secretpassword2"
}
```

#### ✅ Response

```json
{
  "token": "[JWT_TOKEN]"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 2.4 Logout

* **Endpoint:** `/api/users/logout`
* **Method:** `GET`
* **Authorization:** Bearer Token

#### 🔁 Status Codes

* `200 OK`, `401 Unauthorized`, `404 Not Found`

---

### 2.5 Update User

* **Endpoint:** `/api/users/update`
* **Method:** `POST`

#### 📥 Request Body

```json
{
  "name": "Abhishek a",
  "password": "secretpassword2",
  "email": "jonoe@gmail.com",
  "countryCode": "US",
  "phoneNumber": "134566690",
  "address": "123 Main Street"
}
```

#### ✅ Response

Returns updated user details.

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `500 Internal Server Error`

---

## 🔑 3. Authentication Endpoints

### 3.1 Send OTP for Password Reset

* **Endpoint:** `/api/auth/password-reset/send-otp`
* **Method:** `POST`
* **Authorization:** Bearer Token

#### 📥 Request Body

```json
{
  "identifier": "236480"
}
```

#### ✅ Response

```json
{
  "message": "OTP sent successfully to: jonoe@gmail.com"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 3.2 Verify OTP for Password Reset

* **Endpoint:** `/api/auth/password-reset/verify-otp`
* **Method:** `POST`
* **Authorization:** Bearer Token

#### 📥 Request Body

```json
{
  "identifier": "236480",
  "otp": "123456"
}
```

#### ✅ Response

```json
{
  "passwordResetToken": "[Token]"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

### 3.3 Reset Password

* **Endpoint:** `/api/auth/password-reset/verify-otp`
* **Method:** `POST`
* **Authorization:** Bearer Token

#### 📥 Request Body

```json
{
  "identifier": "236480",
  "resetToken": "[Token]",
  "newPassword": "newsecretpassword2"
}
```

#### ✅ Response

```json
{
  "message": "Password reset successfully"
}
```

#### 🔁 Status Codes

* `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

---

## ⚠️ Error Handling

Global exception handling covers the following scenarios:

* `404 Not Found`: Resource not found.
* `401 Unauthorized`: Invalid or missing authentication.
* `400 Bad Request`: Malformed requests or validation failures.
* `500 Internal Server Error`: On database or logic errors.

> This documentation provides a complete overview of the endpoints, requests, and responses. You can expand it with sample responses or curl examples as needed.
