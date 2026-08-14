# 🛡️ SENTINEL GUARD 2 — Web Edition
**Military-Grade Encrypted Vault — Full Stack Web Application**
Lead Architect: **Muhammad Hammad Saleem**

---

## 🚀 QUICK START

### Prerequisites
| Requirement | Version |
|:---|:---|
| **Node.js** | v16 or higher — https://nodejs.org |
| **MySQL** | v8.0 or higher |
| **npm** | Comes with Node.js |

---

### Step 1 — Set up the Database

Make sure MySQL is running, then run:

```bash
mysql -u root -p < sql_scripts/setup.sql
```

This creates the `sentinel_guard_db` database and all tables automatically.

---

### Step 2 — Configure `.env`

Open `.env` and fill in your MySQL credentials:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_actual_mysql_password   # ← change this
DB_NAME=sentinel_guard_db

# Generate a fresh SYSTEM_KEY with: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
SYSTEM_KEY=<paste_your_generated_key_here>

# Generate a fresh SESSION_SECRET with: node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
SESSION_SECRET=<paste_your_generated_secret_here>

PORT=3000
```

> ⚠️ **Never commit `.env` to git.** The `.gitignore` already excludes it.
> Generate your own `SYSTEM_KEY` and `SESSION_SECRET` using the commands above — never reuse keys from documentation.

---

### Step 3 — Install & Run

```bash
# Install dependencies
npm install

# Start the server
npm start

# Open in browser
# http://localhost:3000
```

---

## 🔒 Security Architecture

| Layer | Protocol |
|:---|:---|
| **Layer 1** | BCrypt password hashing (12 rounds) |
| **Layer 2** | Security question on every login |
| **Layer 3** | AES-256-CBC envelope encryption (per-user master keys) |
| **Layer 4** | 5-minute idle auto-lock with global activity tripwire |
| **Audit** | Full audit trail in MySQL for all events |

---

## ✨ UI Features

- **Interactive cyber canvas** — particle network + matrix rain responding to cursor
- **Glitch title animation** with RGB channel split
- **Boot sequence** simulating cryptographic initialization
- **Typewriter effect** for decrypted note display
- **Custom glow cursor** with crosshair and radar sweep
- **Auto-lock countdown timer** with color-coded urgency
- **Toast notifications** for all system events

---

## 📁 Project Structure

```
Sentinel_Guard_2/
├── server.js                 ← Express entry point
├── package.json
├── .env                      ← DB credentials & keys (edit this!)
├── db/
│   └── database.js           ← MySQL pool + schema init
├── config/
│   └── crypto.js             ← AES-256 encryption engine
├── routes/
│   ├── auth.js               ← Register, login, recover, logout
│   └── vault.js              ← CRUD for encrypted notes + audit
├── sql_scripts/
│   └── setup.sql             ← Run once to create DB & tables
└── public/
    ├── index.html            ← Single-page application shell
    ├── css/style.css         ← Full cyber-themed stylesheet
    └── js/
        ├── canvas.js         ← Interactive background engine
        └── app.js            ← Frontend SPA logic
```
