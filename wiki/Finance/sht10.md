---
statementOfActivities:
  income:
    - label: Corporate Sponsors
      amount: 78550.77
    - label: Individual Sponsors
      amount: 19197.34
    - label: Forfeited Attendance Deposit
      amount: 1909.65
  expenses:
    - label: Food and Beverage
      amount: 48570.4
    - label: Swag
      amount: 24928.5
    - label: Prize
      amount: 5760.5
    - label: Accommodation
      amount: 5100
    - label: Transportation
      amount: 4109.2
    - label: Handling fees and withholding tax
      amount: 3000
    - label: Contingency
      amount: 2392.82
    - label: Ticketing Platform
      amount: 800
    - label: Equipment
      amount: 500
    - label: Parking
      amount: 285
---

{% render 'EventBox', name: ref %}

:::lead
Final income and expenses for {% render 'Event', name: ref %}, closing a surplus of ฿4,211.34.
:::

{% render 'StatementOfActivities', data: page.statementOfActivities %}

# Notes

- Cleverse sponsored the venue, so there is no venue cost.
- Attendance deposits are shown net. Only the forfeited part counts as income.
- Contingency covers what went over budget on accommodation, equipment and ticketing.
- As of Dec 30
