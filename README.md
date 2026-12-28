# money_without_numbers

> https://www.thoughtscript.io/papers/000000000015

> https://www.thoughtscript.io/blog/000000000051

*A.I. helped generate some of the Python and estimation artifacts using my Blog Post and Paper above as a guide to demonstrate the feasibility and help authenticate the originality of these ideas.*

## Links and Summary

- [NNC-2024.pdf](./_pdf/NNC-2024.pdf) - draft
- [Commodities](./_commodities/) - quick estimation of `$0.01/1 Unit`, `$0.01/5 Units` savings from increased accuracy in pricing.
- [Jupyter](./jupyter/)
    - An example demonstrating how one might craft a currency to be continuously printed (*en masse*) with no net inflationary effect is demonstrated (per [thoughtscript.io2020](https://www.thoughtscript.io/blog/000000000051)) using a "cooldown" is [provided](./jupyter/04_Cooldown_Currency_Extreme_Issuance_With_Charts.ipynb).
        * This is a **Time-Dependent**, so-called, **Conditional-Transfer Mechanism**.
    - A lab demonstrating multiple topics discussed in the original blog and paper is also [provided](./jupyter/02_Exact_Arithmetic.ipynb) including "lossless non-monetary interchange" ("arbitrary precision rational storage").
        * This involves non-numeric intermediaries for storing and capturing values.
    - A [lab](./jupyter/05_Non_Numeric_Currency_Mereological_Transactions.ipynb) demonstrating the use of a complex Pricing Mechanism, Transactions, and Barter but without numbers (or an index or store of value using numbers to track numeric Prices).

## Python

```bash
docker build .

# sha256:c4886538f602680cb080e3106b954389227a01c92e79b
docker run -p 8888:8888 sha256:c4886538f602680cb080e3106b954389227a01c92e79b

# Open URL
##  http://127.0.0.1:8888/tree?token=1e2144dfb46570a9654f0d97ba12af68f19d194562c44b8f
```