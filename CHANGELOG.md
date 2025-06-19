# Changelog

## Version 0.0.4
### ✨ New Features
*   **Department & Agent Management:** Implemented comprehensive screens and logic for departments, including listing, details, and managing department agents.
*   **Offline & Syncing:** Full support for offline transactions, offline mode for analytics, and enhanced offline syncing logic to prevent race conditions.
*   **Internationalization & Finance:** Added support for new currencies (e.g., Mauritanian Ouguiya) and improved currency conversion logic, with the ability to calculate operation costs and use transaction pricing instead of just fees.
*   **Security & Authentication:** Integrated `expo-local-authentication` and enhanced security features using `expo-crypto` for secure user actions.
*   **Transaction Utilities:** Added functionality for users to share and download transaction records.

### ⬆️ Updates
*   **Department Workflow:** Refactored the department detail screen and introduced hooks (`useDepartments`, `useReports`) to manage department data efficiently.
*   **UI/UX Refinement:** Enhanced user experience with features like controlling pin code visibility and improving notifications (e.g., clearer "no currency alert" message).
*   **System Stability:** Addressed and fixed critical bugs related to duplicate offline syncing and race conditions during status updates.
*   **Data Flow:** Improved error handling and modernized network checks using `expo-local-authentication` and `@react-native-community/netinfo`.

### ➖ Removed
*   No major features were explicitly removed in this version.

### 🛠️ Fixes
*   Fixed issues related to inaccurate currency conversions.
*   Resolved discrepancies in status names when dealing with canceled transactions involving installments.
*   Improved general application performance and stability in handling network transitions.