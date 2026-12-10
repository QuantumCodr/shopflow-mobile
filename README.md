# ShopFlow

**ShopFlow** is a Flutter application designed to manage the everyday activities of a small retail shop. It brings product catalogue management, inventory tracking, checkout, sales records and business reports into one workspace.

> **Project Stage:** Active Development. ShopFlow is not yet production-ready. Its core application structure and V1 database definition are in place, but database installation, authentication, business workflows and security still require end-to-end verification.

## Table of Contents

1. [What ShopFlow Includes](#what-shopflow-includes)
2. [Technology Stack](#technology-stack)
3. [Getting Started](#getting-started)
4. [Browser Development](#browser-development)
5. [Database](#database)
6. [Documentation](#documentation)
7. [Team Contributions](#team-contributions)
8. [Security Basics](#security-basics)
9. [Current Limitations](#current-limitations)
10. [License](#license)

## What ShopFlow Includes

ShopFlow provides the following features:

- Account registration, sign-in and password-management screens.
- First-time shop setup and shop settings.
- Product catalogue and category management.
- Inventory balances, stock receiving and stock adjustments.
- Point of Sale (POS) cart and checkout.
- Sales history and business reports.
- A home dashboard displaying daily sales, transaction count, low-stock items and recent sales.

The application contains screens, services and repositories for these areas. Complete operation depends on correctly configured Supabase authentication, database schema, security policies and functions.

## Technology Stack

| Area | Technology |
|---|---|
| Application | Flutter / Dart |
| Authentication | Supabase Auth |
| Main Database | Supabase PostgreSQL |
| Configuration | `flutter_dotenv` and a local `.env` file |
| Shared Feature Refresh | `ShopFlowEvents` |

PostgreSQL is the authoritative data store. The current source does not contain a completed SQLite cache or offline transaction-sync implementation. ShopFlow cannot safely complete sales or inventory transactions while disconnected.

## Getting Started

### Requirements

Before setting up ShopFlow, ensure that you have the following:

- Flutter SDK and Dart SDK compatible with the constraints in `pubspec.yaml`.
- Android Studio or another Android SDK installation for Android development.
- A Supabase project.
- Git installed on your computer.

### Local Setup

**Step 1: Clone the repository**

Open your terminal and run:

```powershell
git clone https://github.com/QuantumCodr/shopflow-mobile.git
cd shopflow-mobile
```

**Step 2: Install project dependencies**

```powershell
flutter pub get
```

**Step 3: Create the environment file**

```powershell
Copy-Item .env.example .env
```

**Step 4: Configure Supabase credentials**

Open the `.env` file and provide your Supabase project URL and publishable key:

```dotenv
SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
```

**Step 5: Configure the database**

Follow the instructions in [Database and Security](docs/DATABASE_AND_SECURITY.md).

The canonical `SHOPFLOW_DATABASE.sql` file is intended for a new or empty Supabase project only. Do not run it over an existing database containing data.

**Step 6: Check and run the application**

Format the code:

```powershell
dart format lib
```

Analyze the project:

```powershell
flutter analyze
```

Run the automated tests:

```powershell
flutter test
```

Launch the application:

```powershell
flutter run
```

## Browser Development

For browser testing with a stable local origin, run:

```powershell
flutter run -d web-server --web-hostname localhost --web-port 7357
```

Then open the following address in your browser:

```text
http://localhost:7357
```

Keep the hostname, port and browser profile unchanged during a PKCE authentication flow.

See the [Developer Setup Guide](docs/DEVELOPER_GUIDE.md) for authentication redirect configuration.

## Database

`SHOPFLOW_DATABASE.sql` is the single canonical V1 fresh-install database definition.

It includes:

- Application database schema.
- Database indexes.
- Row Level Security (RLS) policies.
- Authentication and inventory triggers.
- Business functions used by the current Flutter repositories.

### Database Functions

The database includes three main business functions:

| Function | Description |
|---|---|
| `receive_stock` | Receives stock and records the inventory movement. |
| `adjust_stock` | Adjusts inventory quantities and records the movement. |
| `complete_sale` | Validates and records a sale, updates inventory and records sale movements. |

The SQL definition has been inspected, but a successful fresh installation and end-to-end test against a separate Supabase project are still required.

**Important:** Existing databases should be updated through reviewed incremental migrations. Do not run the fresh-install SQL file against an existing database containing important data.

## Documentation

ShopFlow provides documentation for users, developers and contributors.

| Document | Description |
|---|---|
| [Shop User Guide](docs/USER_GUIDE.md) | Explains everyday shop workflows and application usage. |
| [Developer Setup Guide](docs/DEVELOPER_GUIDE.md) | Covers local setup, configuration and development commands. |
| [Architecture Overview](docs/ARCHITECTURE.md) | Explains the application structure and data flow. |
| [Database and Security](docs/DATABASE_AND_SECURITY.md) | Covers database tables, money representation, RLS and database functions. |
| [Contributing Guide](docs/CONTRIBUTING.md) | Explains code and documentation contribution practices. |
| [Project Status](docs/PROJECT_STATUS.md) | Describes implemented features, known limitations and remaining work. |

The complete documentation index is available in [docs/README.md](docs/README.md).

## Team Contributions

ShopFlow was developed through collaborative teamwork. Each team member contributed to different areas of the project, including planning, interface development, authentication, database implementation, system integration and testing.

| Team Member | Student ID Number | Area of Responsibility | Contribution |
|---|---|---|---|
| Member 1:  [Marian Nyandebo] | 905005859 | | Project Coordination and Documentation | Requirements gathering, project planning, coordination and technical documentation. |
| Member 2: [Marian Kargbo ] | [905005052 ] | UI/UX Design and Frontend Development | Interface design, screen layouts, navigation and Flutter frontend development. |
| Member 3: [ Sharon Mary Ramatha Koroma | 905006201 | Authentication and User Management | Registration, sign-in, password management and Supabase authentication. |
| Member 4: [Full Name] | [Student ID] | Database and Backend Development | PostgreSQL database structure, database functions, inventory management and security policies. |
| Member 5: [Full Name] | [Student ID] | System Integration and Testing | Feature integration, debugging, functionality checks and application testing. |

### Collaborative Development

Although each member had specific responsibilities, ShopFlow was developed through collaboration and shared decision-making. Team members worked together to exchange ideas, solve technical challenges, integrate application components and improve the overall functionality of the system.

The combined contributions helped establish ShopFlow as a retail management application that brings essential shop operations into one platform.

## Security Basics

Security is an important consideration in ShopFlow because the application handles shop information, inventory records and sales transactions.

The following security practices should be observed:

- Never commit `.env` files, passwords, access tokens, customer data or other confidential information to the repository.
- The Flutter client must use the Supabase publishable key, never a service-role key.
- Enforce authorization through PostgreSQL Row Level Security (RLS) policies and carefully reviewed database functions.
- Do not rely on hiding a
