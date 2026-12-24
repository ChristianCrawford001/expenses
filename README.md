# Expenses

An expense tracker made with Flutter. Add what you spend and see where your money goes.

## Features

- **Add expenses** with a title, amount, date and category (food, travel, leisure or work)
- **Pie chart** of your spending by category
- **Last 7 days** switch that filters both the list and the chart
- **Undo** when you delete something by mistake
- **Light and dark mode**, following your phone's setting
- **Wide layout** that puts the chart beside the list when you turn your phone sideways

Expenses are kept in memory, so they reset when you close the app.

## Run it

You need [Flutter](https://docs.flutter.dev/get-started/install) and a phone or emulator. From the
project folder:

```bash
flutter pub get
```

```bash
flutter run
```

## How it's built

The app is written in Dart. The chart uses [fl_chart](https://pub.dev/packages/fl_chart).

| File | What it does |
| --- | --- |
| `lib/widgets/expenses.dart` | The main screen: the list, the filter, adding and deleting |
| `lib/widgets/new_expense.dart` | The form for a new expense, and its input checks |
| `lib/widgets/chart/chart.dart` | The pie chart |
| `lib/models/expense.dart` | What an expense is, and the totals for each category |

## Credits

The base app comes from a Flutter course. I extended it with the last 7 days filter, and replaced the
original bar chart with a pie chart.
