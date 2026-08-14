# 🛠 LightMoving UTF8MB4 Converter

![Version](https://img.shields.io/badge/version-1.0.24)
![WordPress](https://img.shields.io/badge/WordPress-7.1-blue)
![License](https://img.shields.io/badge/license-GPL%20v2-green)

Safely scan and convert WordPress database tables to utf8mb4 for emoji and 4-byte Unicode support.

---

## 🔍 Overview

LightMoving UTF8MB4 Converter helps modernize older WordPress databases that still use:

- latin1
- utf8
- legacy collations
- non-utf8mb4 table structures

The plugin scans your WordPress database tables, identifies tables needing conversion, and provides a safe administrator-controlled conversion workflow.

---

## ⚡ Features

- Database charset and collation scan
- WordPress table scan using the active table prefix
- utf8mb4 server capability detection
- Backup confirmation workflow
- Required CONVERT confirmation step
- Individual WordPress table conversion
- Clean conversion logging
- Responsive modern admin interface
- No automatic conversion on activation
- Direct Tools link from Plugins page

---

## 🖥 Designed For

This utility is especially useful for:

- older WordPress websites
- migrated hosting environments
- multilingual websites
- emoji support issues
- legacy latin1 databases
- utf8 compatibility upgrades
- Themify and older builder installs

---

## 🔒 Safety First

The plugin intentionally requires:

- administrator access
- backup confirmation
- manual CONVERT confirmation

No database conversion occurs automatically on activation.

---

## 📦 Installation

1. Upload the plugin to `/wp-content/plugins/`
2. Activate the plugin
3. Go to:

```txt
Tools → LightMoving UTF8MB4 Converter
```

4. Review your database status
5. Create a complete database backup
6. Run the conversion workflow

---

## 🔄 Conversion Workflow

The plugin:

1. Detects current database charset/collation
2. Scans WordPress tables using the active prefix
3. Identifies tables requiring utf8mb4 conversion
4. Requires administrator confirmation
5. Converts database defaults
6. Converts WordPress tables individually
7. Displays a clean conversion summary log

---

## 🧠 Example Conversion Queries

```sql
ALTER DATABASE database_name
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

```sql
ALTER TABLE wp_posts
CONVERT TO CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

---

## 📸 Screenshots

### Database Scan
Review current database charset, collation, and table status.

### Safe Conversion Workflow
Backup confirmation and manual conversion approval.

### Conversion Success Summary
Clean logging and conversion verification after completion.

---

## 📜 Changelog

### 1.0.24





- Updated for WordPress 7.1

### 1.0.18
- WordPress 7.1 compatibility

### 1.0.17
- Updated WordPress.org release

### 1.0.16
- Updated plugin for WordPress 7.1

### 1.0.13
- Renamed plugin to LightMoving UTF8MB4 Converter for WordPress.org name distinctiveness
- Updated slug, text domain, headers, and language references

### 1.0.11
- Added targeted PHPCS documentation around intentional database conversion queries

### 1.0.10
- Added properly placed translator comments for placeholder strings
- Finalized Plugin Check cleanup

### 1.0.9
- Improved WordPress Plugin Check compatibility
- Removed discouraged set_time_limit usage
- Added translator comments and database operation documentation

### 1.0.8
- Restored package from the last confirmed working runtime build
- Added translation-ready POT language template
- Added GitHub README.md documentation
- Improved WordPress.org readme formatting and compatibility

### 1.0.4
- Added direct Tools link on the Plugins page

### 1.0.3
- Added polished success banner
- Improved conversion log UI

### 1.0.2
- Fixed stacked conversion notice output

### 1.0.1
- Improved conversion summary rendering

### 1.0.0
- Initial release
- Database utf8mb4 scanning
- WordPress table conversion workflow
- Backup confirmation system

---

## ⚖ License

GPL v2 or later
