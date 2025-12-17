# 🧑‍💼 Worker Collection Manager

![Java](https://img.shields.io/badge/Java-17+-orange?logo=openjdk)
![Swing](https://img.shields.io/badge/UI-Swing-4D8C57?logo=swing)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql)
![UDP](https://img.shields.io/badge/Protocol-UDP-007EC6)
![Client-Server](https://img.shields.io/badge/Architecture-Client--Server-blueviolet)

> 🧩 Multi-user `Worker` collection manager: **Swing desktop client** + **UDP/NIO server** + **PostgreSQL**.

---

## 🧰 Tech stack

> ✅ Core

* ☕ **Java 17+**
* 🖥️ **Swing** (GUI + custom painting via `Graphics`)
* 📡 **UDP + Java NIO** (server non-blocking, client blocking)
* 🐘 **PostgreSQL** (JDBC)
* 🔐 **SHA-512** password hashing
* 📜 **Logback** logging (server)

---

## 🧱 Architecture

> 🟣 Client–Server + DB + in-memory collection

```text
[ Swing Client ]  <== UDP (serialized objects) ==>  [ Server (NIO + threads) ]  -> JDBC ->  [ PostgreSQL ]
   • Login/UI                                         • Command dispatcher           • users/workers
   • Table + Map                                      • In-memory collection
   • i18n                                             • Auth + ownership rules
```

### 🔑 Auth & ownership

* 👤 Register / login required for mutating actions
* 🧾 Each `Worker` is linked to its creator (userId)
* ✋ Update/delete allowed **only for your own** workers

### ⚙️ Concurrency (server)

* 🧵 Multiple executors: command processing / DB tasks / response sending
* 🔒 Synchronized access to the in-memory collection

---

## 🚀 How to run (Gradle)

> 🟢 Prerequisites

* Java **17+**
* PostgreSQL instance
* UDP port reachable between client and server

### 1) 🐘 Database

Create:

* `users` and `workers` tables (`workers` has FK to owner user)
* a sequence for `workers.id` (DB-generated IDs)

### 2) ⚙️ Configuration (typical)

**Server**

* `SERVER_PORT`
* `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`

**Client**

* `SERVER_HOST`, `SERVER_PORT`
* `LOCALE` (e.g. `ru_RU`, `no_NO`, `sq_AL`, `en_IN`)

### 3) 🛠️ Build & start

```bash
# Build
./gradlew clean build

# Run server (option A: from built JAR)
java -jar server/build/libs/server.jar

# Run client (option A: from built JAR)
java -jar client/build/libs/client.jar
```

✅ Start server → start 1+ clients → register/login → manage the collection via GUI.

---

## 🖼️ UI Screens (what’s inside)

> 🧩 Main parts

### 🔐 Auth window

* login / sign-up
* network + validation error dialogs

### 🧾 Main window

**📋 Table view**

* shows all visible workers
* add / edit / delete (edit/delete only if owned)

**🗺️ Map / Canvas view**

* visualizes workers (colors per user)
* click to select + show details
* animations on add/update/remove

---

## 🖼️ Screenshots

* 🔐 **Login screen**
  ![Login](docs/screenshots/login-screen.png)

* 📝 **Sign up screen**
  ![Sign up](docs/screenshots/signup-screen.png)

* 🧾 **Main window (table view)**
  ![Main window](docs/screenshots/main-window.png)

* ✏️ **Edit worker window**
  ![Edit window](docs/screenshots/edit-window.png)

* 🎨 **Drawing / Map window**
  ![Drawing window](docs/screenshots/drawing-window.png)

