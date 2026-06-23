# Single Login Mode Selector

Control how WordPress handles multiple login attempts with flexible single-session enforcement modes.

---

## 📖 Overview

**Single Login Mode Selector** is a lightweight WordPress security plugin that gives administrators complete control over how duplicate user logins are handled.

Instead of relying on a fixed login restriction method, the plugin allows you to choose between multiple enforcement modes. You can either terminate the existing session when a new login occurs or block the new login attempt while keeping the current session active.

This flexibility makes it ideal for membership websites, learning platforms, subscription services, and any site where account sharing needs to be controlled.

---

## ✨ Features

* Multiple login enforcement modes
* Force logout existing session
* Block new login attempts with warning alerts
* Simple and user-friendly settings page
* Lightweight and performance-friendly
* Improves account security
* Helps prevent account sharing

---

## ⚙️ Available Modes

### 🔄 Force Logout Mode

When a user logs in from a new device or browser:

* The new login is allowed
* The existing active session is terminated automatically

**Best for:** Sites that prioritize uninterrupted access for the latest login.

---

### 🔒 Alert Lock Mode

When a user attempts to log in from another device or browser:

* The existing session remains active
* The new login attempt is blocked
* A warning message is displayed

**Best for:** Membership and subscription websites where account sharing must be prevented.

---

## 🚀 Installation

1. Download the plugin ZIP file.
2. Navigate to **WordPress Admin → Plugins → Add New**.
3. Click **Upload Plugin**.
4. Select the ZIP file and install.
5. Activate the plugin.
6. Configure the desired login mode from the plugin settings page.

---

## 📋 Requirements

| Requirement | Version       |
| ----------- | ------------- |
| WordPress   | 6.0+          |
| PHP         | 7.4+          |
| User Role   | Administrator |

---

## 🎯 Perfect For

* Membership websites
* Online learning platforms
* Subscription services
* Community websites
* Client portals
* Premium content websites

---

## 🤝 Contributing

Contributions, feature requests, and bug reports are welcome.

Feel free to open an issue or submit a pull request.

---

## 📄 License

This plugin is licensed under the **GPL v2 or later** license.
