# bank_api
# Bank Management API

A simple REST API built with **Python Flask** and **SQLite**.

---

## Requirements

```bash
pip install flask
```

---

## Project Structure

```
bank/
├── bank_api.py   # Main API file
├── bank.db       # SQLite database (auto-generate hoga)
└── README.md
```

---

## who to run

```bash
python bank_api.py
```

Server: `http://127.0.0.1:5000`

---

## Database Tables

```sql
CREATE TABLE accounts (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    name       TEXT,
    account_no TEXT UNIQUE,
    balance    REAL DEFAULT 0
)
```

---

## API Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/` | API status |
| GET | `/accounts` | ALL accounts |
| GET | `/account/<acc_no>` | ONE  account |
| POST | `/add_account` | NEW account added |
| POST | `/deposit` | save All money |
| POST | `/withdraw` | amount withdraw|
| POST | `/transfer` | Transfer karo |
| GET | `/transactions/<acc_no>` | Transaction history |
| DELETE | `/delete_account/<acc_no>` | Account delete |

---

## Usage Examples

### 1. cheak all  Accounts 
```bash
curl http://127.0.0.1:5000/accounts
```
**Response:**
```json
{
  "total": 3,
  "accounts": [
    {"id": 1, "name": "Ali Ahmed", "account_no": "ACC-001", "balance": 50000}
  ]
}
```

---

### 2.  New  Account 
```bash
curl -X POST http://127.0.0.1:5000/add_account \
  -H "Content-Type: application/json" \
  -d '{"name":"Fatima","account_no":"ACC-004","balance":20000}'
```
**Response:**
```json
{"message": "Account added!"}
```

---

### 3. Amount (Deposit)
```bash
curl -X POST http://127.0.0.1:5000/deposit \
  -H "Content-Type: application/json" \
  -d '{"account_no":"ACC-001","amount":5000}'
```
**Response:**
```json
{
  "message": "Amount deposit succesfully!",
  "account_no": "ACC-001",
  "deposited": 5000,
  "new_balance": 55000
}
```

---

### 4.Amount  (Withdraw)
```bash
curl -X POST http://127.0.0.1:5000/withdraw \
  -H "Content-Type: application/json" \
  -d '{"account_no":"ACC-001","amount":2000}'
```
**Response:**
```json
{
  "message": "Amount withdrw succesfully!",
  "account_no": "ACC-001",
  "withdrawn": 2000,
  "new_balance": 53000
}
```

---

### 5. Transfer Amount
```bash
curl -X POST http://127.0.0.1:5000/transfer \
  -H "Content-Type: application/json" \
  -d '{"from_acc":"ACC-001","to_acc":"ACC-002","amount":10000}'
```
**Response:**
```json
{
  "message": "Transfer !",
  "from": "ACC-001",
  "to": "ACC-002",
  "amount": 10000
}
```

---

### 6. Transaction History
```bash
curl http://127.0.0.1:5000/transactions/ACC-001
```
**Response:**
```json
{
  "account_no": "ACC-001",
  "total": 3,
  "transactions": [
    {"id": 1, "type": "Deposit", "amount": 5000, "date": "2025-01-01"},
    {"id": 2, "type": "Withdraw", "amount": 2000, "date": "2025-01-01"}
  ]
}
```

---

### 7. Account Delete Karo
```bash
curl -X DELETE http://127.0.0.1:5000/delete_account/ACC-004
```
**Response:**
```json
{"message": "Account deleted!"}
```

---
## Tech Stack

- **Language:** Python 3
- **Framework:** Flask
- **Database:** SQLite3
- **Format:** JSON

- # user link
- https://github.com/m9544998/bank_api
- # coder:
- MAHEEN ASAD
