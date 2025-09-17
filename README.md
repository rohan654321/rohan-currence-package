# Rohan's Currency Flag Selector

A small **React component** to select currencies with country flags. Perfect for navbars, forms, or any UI where you want users to choose a currency visually.

![React](https://img.shields.io/badge/React-17+-blue?logo=react)

---

## Features

- Shows currency symbols (like `$`, `€`, `₹`)  
- Displays the corresponding country flag  
- Dropdown selector for easy selection  
- Lightweight and simple to integrate  
- Fully compatible with React 17+  

---

## Installation

Using npm:

```bash
npm install rohan-currency-flag-selector


import React from "react";
import { CurrencySelector } from "rohan-currency-flag-selector";

export default function App() {
  return (
    <div>
      <h1>Select Currency</h1>
      <CurrencySelector />
    </div>
  );
}



| Prop         | Type                                                         | Default                            | Description                          |
| ------------ | ------------------------------------------------------------ | ---------------------------------- | ------------------------------------ |
| `value`      | `string`                                                     | `""`                               | The currently selected currency      |
| `onChange`   | `(value) => void`                                            | `undefined`                        | Callback when currency changes       |
| `currencies` | `Array<{code: string, symbol: string, countryCode: string}>` | Default list of popular currencies | Custom list of currencies to display |



import React, { useState } from "react";
import { CurrencySelector } from "rohan-currency-flag-selector";

const currencyList = [
  { code: "USD", symbol: "$", countryCode: "US" },
  { code: "EUR", symbol: "€", countryCode: "EU" },
  { code: "INR", symbol: "₹", countryCode: "IN" }
];

export default function App() {
  const [currency, setCurrency] = useState("USD");

  return (
    <CurrencySelector
      value={currency}
      onChange={setCurrency}
      currencies={currencyList}
    />
  );
}
