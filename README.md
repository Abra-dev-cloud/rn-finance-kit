# rn-finance-kit

> Production-ready React Native screens for finance apps. Drop-in, theme it, ship it.

**[Live Demo](https://rn-finance-kit.vercel.app)** · Built by [Abraham Cheruiyot](https://abraham-portfolio-blush.vercel.app/)

---

## What's included

| Screen | Description |
|--------|-------------|
| `DashboardScreen` | Balance card, quick actions, recent transactions |
| `TransactionsScreen` | Filterable transaction list with categories |
| `BudgetScreen` | Monthly overview chart + category progress bars |
| `AddExpenseScreen` | Category picker, numpad input, note field |

Plus 12+ reusable components: `BalanceCard`, `TransactionItem`, `BudgetBar`, `CategoryPicker`, `NumPad`, and more.

---

## Quick start

```bash
git clone https://github.com/Abra-dev-cloud/rn-finance-kit
cp -r rn-finance-kit/screens/ your-app/src/screens/
cp -r rn-finance-kit/components/ your-app/src/components/
cp rn-finance-kit/theme.js your-app/src/theme.js
npx expo install react-native-svg @react-navigation/native
```

---

## Theming

Everything runs off a single `theme.js`:

```js
export const theme = {
  accent:  '#4ade80',
  bg:      '#0f0f0e',
  surface: '#1a1a18',
  text:    '#f0ede8',
  red:     '#f87171',
  amber:   '#fbbf24',
};
```

Light and dark themes both supported out of the box.

---

## License

MIT — free to use in personal and commercial projects.

Made with intention in Nairobi 🇰🇪
