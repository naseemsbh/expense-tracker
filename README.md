# Trackor · Expense Tracker Pro

Trackor is a personal finance app built with Flutter and Firebase. Track income and expenses across cash wallets and manually added bank accounts, review monthly spending, and set money aside in savings pots.

## App preview

| **Home dashboard** | **Transaction history** | **Savings pot details** |
| :---: | :---: | :---: |
| <a href="docs/screenshots/dashboard.webp"><img src="docs/screenshots/dashboard.webp" width="200" alt="Home dashboard"></a> | <a href="docs/screenshots/transaction-history.webp"><img src="docs/screenshots/transaction-history.webp" width="200" alt="Transaction history"></a> | <a href="docs/screenshots/savings-pot-details.webp"><img src="docs/screenshots/savings-pot-details.webp" width="200" alt="Savings pot details"></a> |
| See recent activity and open balance, expense, savings, and analysis shortcuts. | Browse entries by month and filter by account. | View the pot balance and access deposits, withdrawals, and activity history. |

[View the full screenshot walkthrough](docs/screenshots.md)

## Features

| Feature | What it does |
| --- | --- |
| Dashboard and accounts | Review recent activity and tracked balances. Add cash wallets or enter bank account details and opening balances manually. |
| Income and expenses | Record transactions, assign categories and tags, and filter history by account or month. |
| Money and analysis | Set monthly budgets and explore spending, income, and category breakdowns. |
| Transfers | Record transfers between tracked accounts and log expenses associated with contacts through the **Pay Anyone** screen. |
| Savings pots | Create a pot for a goal, allocate a portion of a tracked balance, review pot activity, and close the pot when done. |
| Sign-in and MPIN | Sign in with Firebase Authentication and use the in-app MPIN prompts for selected actions. |

Bank accounts, transfers, and **Pay Anyone** are ledger entries managed in Firestore. Phone verification during onboarding uses a prototype check.

## Tech stack and project structure

| Technology | Role |
| --- | --- |
| Flutter and Dart | Mobile UI and app logic |
| Firebase Authentication | Registration and sign-in |
| Cloud Firestore | User profiles, accounts, transactions, pots, and budgets |
| SharedPreferences | Local sign-in convenience data |

The Flutter entry point is [`lib/main.dart`](lib/main.dart). The feature modules under [`lib/features`](lib/features) cover authentication, accounts, transactions, money and analysis, savings pots, and profiles.

## Run on Android

1. Install Flutter, the Android SDK, and JDK 17.
2. In your Firebase project, register the Android app with the package name `com.example.expense_tracker`. Place its `google-services.json` in `android/app/`.
3. Enable Email/Password sign-in and configure Cloud Firestore for your test account and its data.
4. From the project root, run the following with an Android emulator or device connected.

   ```sh
   flutter pub get
   flutter run
   ```

## Author

Naseem Sabah A P  
B.Tech Computer Science Engineering  
Cochin University of Science and Technology (CUSAT)

[Portfolio](https://naseem-portfolio.onrender.com/)
