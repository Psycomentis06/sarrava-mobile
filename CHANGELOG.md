# Changelog

## Version 0.0.3
### ✨ New Features
*   **Reports Module:** Added full functionality for viewing, listing, filtering, and adding reports, including dedicated reports screens and links.
*   **Currency & Profiles:** Implemented dedicated currency rate screens and enhanced user profile management with integration for profile currency updates.
*   **Supabase Integration:** Full integration of Supabase for robust user authentication and data handling.
*   **Media Handling:** Added support for image and file picking via `expo-image-picker` and `expo-file-system`.
*   **Advanced Transactions:** Introduced transaction tariff screens and new transaction fee fields for more detailed financial tracking.

### ⬆️ Updates
*   **Transactions:** Major overhaul to transaction handling, including dynamic cost calculation, improved validation (first installment, installment), and the ability to filter and update transaction statuses.
*   **Agent System:** Enhanced agent functionality with list, filter, and detailed views, and integrated password management for new agents.
*   **UI/UX Polish:** Introduced a dedicated date picker, added cancel buttons for confirmation dialogues, and refined UI elements like empty list illustrations and icon mappings.
*   **Stability & Backend:** Integrated automatic transaction reloading and screen redirection for improved user flow post-transaction.

### ➖ Removed
*   No significant features were explicitly removed in this release.

### 🛠️ Fixes
*   Resolved bugs in USD calculation.
*   Fixed search input logic following recent commit changes.
*   Improved date manipulation functions and general application stability.