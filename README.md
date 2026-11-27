> **Archived:** This documentation repository is archived and no longer updated.
> For deterministic futures and average-entry formulas, see [`coinpopbit-futures-math`](https://github.com/wlwli1/coinpopbit-futures-math) ([PyPI](https://pypi.org/project/coinpopbit-futures-math/) · [npm](https://www.npmjs.com/package/coinpopbit-futures-math)) and the live [CoinPopBit Average Price Calculator](https://coinpopbit.com/crypto-average-price-calculator/).

# CoinPopBit Average Cost & Break-Even Calculator

Calculate the average entry price of multiple purchases and the sell price needed to cover the fees you enter.

**[Open the calculator](https://coinpopbit.com/crypto-average-price-calculator/)**

This repository documents an existing tool on the CoinPopBit website. It contains usage instructions and calculation examples; the website's application source code is not included.

![CoinPopBit average cost calculator showing two hypothetical purchases and the resulting cost basis and break-even price](assets/average-cost-example.jpg)

*Actual tool screen with hypothetical inputs, checked on November 5, 2026.*

## What it does

- Combine purchase prices, quantities, and buy fee rates.
- Show total quantity, cost including buy fees, and average cost per unit.
- Include the entered sell fee when calculating the break-even sell price.
- Label results in KRW, USD, or USDT. Changing this label does not convert currencies.

## How to use it

1. Open the calculator and choose the currency used by all your inputs.
2. Enter each purchase price, quantity, and buy fee percentage. Add a row for another purchase if needed.
3. Enter the sell fee percentage and select **Calculate average entry price**.
4. Review the cost basis, average price, and break-even price together.

The example values are hypothetical, not current prices or a fee quote for any exchange.

## Worked example

All prices and costs in this example are in USDT. Buy fees are paid as an additional cost in that currency, leaving the purchased quantity unchanged.

| Purchase | Price per unit | Quantity | Buy fee |
| --- | ---: | ---: | ---: |
| 1 | 100 | 1 | 0.1% |
| 2 | 80 | 2 | 0.1% |

With an assumed **0.1% sell fee**, the result is:

| Result | Value |
| --- | ---: |
| Total quantity | 3 units |
| Total cost including buy fees | 260.26 USDT |
| Average cost including buy fees | 86.75333333 USDT per unit |
| Break-even sell price including sell fee | 86.84017351 USDT per unit |

Rounded values are shown. These example results were checked against the live calculator on November 5, 2026.

## Calculation method

For each purchase, let `p` be price, `q` quantity, and `b` the buy fee as a decimal. Let `s` be the sell fee as a decimal (`0.1% = 0.001`).

```text
total quantity = sum(q)
total cost = sum(p * q * (1 + b))
average cost = total cost / total quantity
break-even sell price = average cost / (1 - s)
```

For the example, `100 * 1 * 1.001 + 80 * 2 * 1.001 = 260.26`. Divide by `3`, then by `0.999`, to obtain the average cost and break-even price.

## Assumptions and limits

- Use one currency and one asset throughout a calculation. USD and USDT are different assets.
- Buy fees are modeled as an extra cost in the selected currency. If a fee was deducted from the acquired coin, use the actual received quantity and avoid counting the same cost twice.
- Results exclude slippage, funding, borrowing interest, withdrawals, currency conversion, and taxes. Additional costs can change the actual break-even point.
- This is a purchase-cost model, not a derivatives margin, liquidation, or tax accounting calculator. Results are approximate estimates and do not guarantee execution or profit.

## Maintainer and disclosures

Maintained by CoinPopBit, the publisher of [coinpopbit.com](https://coinpopbit.com/). For an issue, include the input values and expected result in a [GitHub issue](https://github.com/wlwli1/coinpop-average-cost-calculator/issues), or contact [contact@coinpopbit.com](mailto:contact@coinpopbit.com). Do not include account identifiers, API keys, or private trading records.

CoinPopBit is an information publisher, not an exchange. This tool is for information and education, not investment advice. Some links on the CoinPopBit website are partner links; CoinPopBit may receive compensation for eligible registrations or trades. See the [editorial policy](https://coinpopbit.com/editorial-policy/) for the site's approach and disclosures.
