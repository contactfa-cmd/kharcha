# Kharcha

**A daily budget app for India. It tells you how much you can spend today, tracks your card bills, and shows what you're worth, month by month.**

On a ₹1,00,000 salary, the money is mostly gone before the month is. Kharcha takes your income, removes EMIs, fees and savings first, and divides what's left by the days in the month. Every rupee you log comes out of today's budget, so you can see where the money is going while there's still time to change it.

**[Try the demo →](https://contactfa-cmd.github.io/kharcha/)** It opens with sample data and saves only in your browser. No sign-up needed.

![Kharcha on a laptop](docs/screenshots/desktop-today.png)

<p>
  <img src="docs/screenshots/phone-today.png" width="24%" alt="Today screen with payments due and the daily budget ring">
  <img src="docs/screenshots/phone-add.png" width="24%" alt="Adding an expense with the keypad">
  <img src="docs/screenshots/phone-bills.png" width="24%" alt="Bills checklist with credit card statements">
  <img src="docs/screenshots/phone-wealth.png" width="24%" alt="Net worth with a monthly trend">
</p>

*Every screenshot here uses the built-in sample data, not real numbers.*

## Why I built it

I watched a reel where someone broke a ₹1 lakh salary down to ₹3,333 a day, and showed how coffee, Blinkit, Zepto and Swiggy eat that by 6 PM. He asked Indian developers to build an app that tells you every night how you did with money that day.

I'm not a developer. I'm a program director, and I built this with an AI assistant (Claude), working the way I'd run a delivery: requirements, wireframes, review, test, release. I use it every day for my family's spending.

It started as a daily budget. It grew because real life needed more: card bills that are easy to miss, a monthly check of what I own and owe that lived in a spreadsheet, and a phone that other people sometimes pick up.

## What it does

### Know what you can spend today
- **Daily budget after fixed costs.** Income, minus EMIs, school fees, bills and savings, divided by the days in the month. Choose **Fixed** (the same amount every day) or **Rolling** (overspend today and tomorrow's budget shrinks).
- **Three-tap logging.** Amount, category, save. Your most frequent spends (Swiggy, petrol, coffee) appear as one-tap shortcuts.
- **A calculator when you need one.** Tap the calculator icon beside the amount, add up several bills (`240 + 95 × 2`), press `=`, and the total drops into the amount.
- **Month to date.** Budget till date vs spent till date, your average per day vs your budget per day, and a chart of both through the month.
- **Reports.** Week, month or financial year (April to March), a category split, and the days you went over.

<p>
  <img src="docs/screenshots/phone-calculator.png" width="24%" alt="Calculator open inside the add-expense screen">
  <img src="docs/screenshots/phone-plan.png" width="24%" alt="Plan screen with fixed costs">
  <img src="docs/screenshots/phone-recurring.png" width="24%" alt="Setting up a recurring cost">
  <img src="docs/screenshots/desktop-reports-dark.png" width="24%" alt="Reports in dark mode">
</p>

### Plan ahead
- **Recurring costs that post themselves.** EMIs, rent, school fees, insurance and subscriptions are added to your expenses on their due date. Set them to end after a number of payments or in a given month, so a 6-month EMI stops on its own.
- **Planned spends.** Add a car service or a gift ahead of time to see what's left per day for the rest of the month.
- **Goals.** How much to save each month to reach a target, and when you'll actually get there at your current rate.

### Never miss a bill
- **Credit card checklist.** Enter each card once: statement date, due date, autopay, annual fee, rewards, lounge access. Each month the bill shows from the statement date until you tick it as paid.
- **Recurring bills too.** Fixed costs from your Plan appear on Today a few days before they're due (you choose how many) and stay until you confirm payment.
- **Nothing is double-counted.** Ticking a card bill as paid doesn't add an expense, because your card spends are already in your history.

<p>
  <img src="docs/screenshots/phone-bills.png" width="24%" alt="Bills tab: this month, credit cards and recurring payments">
  <img src="docs/screenshots/phone-today.png" width="24%" alt="Payments due on the Today screen">
</p>

### Know what you're worth
- **Monthly net worth.** Once a month, update your balances. Each value starts from last month's, so it takes a minute.
- **Invested vs current.** Investments get two boxes: what you put in and what it's worth now, with the gain shown.
- **Liabilities.** Loans and card dues are subtracted.
- **Overall and liquid.** Mark each item as liquid or not. Cash and mutual funds count in your liquid worth. Your home, gold, ULIP and PPF count in your overall worth. Switch between the two any time.
- **Fully configurable.** Add your own groups and items, reorder them, hide an item without losing its history, or keep tracking something without counting it in the total.
- **Your spreadsheet, in the app.** A table of months with a net worth row and gain %, plus CSV download.

<p>
  <img src="docs/screenshots/phone-wealth.png" width="24%" alt="Overall net worth with trend chart">
  <img src="docs/screenshots/phone-wealth-liquid.png" width="24%" alt="Liquid net worth, with non-liquid items left out">
  <img src="docs/screenshots/phone-networth-table.png" width="24%" alt="Month by month table with invested and current values">
  <img src="docs/screenshots/desktop-wealth.png" width="24%" alt="Net worth on a laptop">
</p>

### Keep it private
- **App lock.** Set a 4-digit PIN. The app asks for it when it opens, and after you've been away for the time you choose (right away, 1, 5 or 15 minutes). Each device has its own PIN.
- **Your data is yours.** Each person can read and write only their own data. The demo keeps everything in your browser.
- **Works on phone and laptop**, with light and dark mode. On iPhone, add it to your Home Screen and it opens like an app.

<p>
  <img src="docs/screenshots/phone-lock.png" width="24%" alt="The PIN lock screen">
</p>

> The PIN is a privacy lock for casual access, such as someone picking up your phone. It is not bank-grade encryption. Keep your phone's own screen lock on too.

## Run your own copy

The whole app is one file, `public/index.html`. It has two modes:

| Where it runs | Sign-in | Where data lives |
|---|---|---|
| Any static host or opened as a file (like the demo) | None | That browser only |
| Firebase Hosting | Google sign-in | Your own Firebase project, synced across your devices |

To host your own synced copy on Firebase's free plan:

1. **Fork** this repository, then create a project at [console.firebase.google.com](https://console.firebase.google.com).
2. In that project, turn on **Authentication → Sign-in method → Google**, and create a **Firestore Database** in production mode.
3. Install the Firebase tool (needs [Node.js](https://nodejs.org)) and deploy:
   ```
   npm install -g firebase-tools
   firebase login
   firebase deploy --project YOUR-FIREBASE-PROJECT-ID
   ```
4. Open `https://YOUR-FIREBASE-PROJECT-ID.firebaseapp.com` and sign in with Google.

The Firebase settings are read from the hosting environment, so there are no keys in the code. `firestore.rules` makes sure each person can read and write only their own data.

## How it's built

- One HTML file with plain JavaScript and CSS. No framework and no build step.
- Firebase Authentication (Google) and Cloud Firestore, with offline support.
- GitHub Actions deploys to Firebase and to the GitHub Pages demo whenever `public/` changes. That means I can ship an update from my phone.

## What's next

- A nightly "how did you do today" notification
- Import your past months of net worth from a spreadsheet
- A simple setup guide for first-time users

Ideas and bug reports are welcome. Open an [issue](../../issues).

## License

[MIT](LICENSE). Use it, change it, share it.
