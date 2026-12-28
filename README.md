# money_without_numbers

> https://www.thoughtscript.io/papers/000000000015

> https://www.thoughtscript.io/blog/000000000051

*A.I. helped generate some of the Python and estimation artifacts using my Blog Post and Paper above as a guide to demonstrate the feasibility and help authenticate the originality of these ideas.*

## Links and Summary

- [NNC-2024.pdf](./_pdf/NNC-2024.pdf) - draft
- [Commodities](./_commodities/) - quick estimation of `$0.01/1 Unit`, `$0.01/5 Units` savings from increased accuracy in pricing.
- [01_Philosophy_and_Originality_Revised.pdf](./_ai_review/01_Philosophy_and_Originality_Revised.pdf) - brief A.I. review of the original idea with special emphasis placed on interesting historical precedents of note.
    * A reminder about Aristotle's seminal influence on the **Theory of Money** - still often credited as the dominant participant to that debate (per Schumpeter and others).
- [Jupyter](./jupyter/) - there are three distinct, somewhat independent, ideas articulated here:
    - **How a Polity Might Print Money Without Inflationary Effects**: 
        * An example demonstrating how one might craft a currency to be continuously printed (*en masse*) with no net inflationary effect is demonstrated (per [thoughtscript.io 2020](https://www.thoughtscript.io/blog/000000000051)) using a "cooldown" is [provided](./jupyter/04_Cooldown_Currency_Extreme_Issuance_With_Charts.ipynb).
        * This is a **Time-Dependent**, so-called, **Conditional-Transfer Mechanism**.
    - **How to Reduce Rounding Effects on Consumer Price Indices (Commonly Called "Inflation") and/or Commodity Supply Chain Expenses**:
        * A lab demonstrating multiple topics discussed in the original blog and paper is also [provided](./jupyter/02_Exact_Arithmetic.ipynb) including "lossless non-monetary interchange" ("arbitrary precision rational storage").
        * This involves non-numeric intermediaries for storing and capturing values.
        * Pertains to **Floating-Point Arithmetic** in Software Engineering/Programming.
        * Rounding and Grouping effects are well-known to cause outlandish distortions in [basic programming arithmetic](https://www.sci.utah.edu/~beiwang/teaching/cs6210-fall-2016/nonassociativity.pdf) and [known to affect](https://www.bls.gov/opub/mlr/2006/10/art5full.pdf) **Consumer Price Indices** (putatively appearing as Inflation more broadly).
    - **How Prices can Losslessly Track Value Without the Use of Numbers**:
        * A [lab](./jupyter/05_Non_Numeric_Currency_Mereological_Transactions.ipynb) demonstrating the use of a complex **Pricing Mechanism**, **Transactions**, and **Barter** but without numbers (or an index or store of value using numbers to track numeric **Prices**). 
            * To be clear this isn't merely **Barter** since it uses an intermediary store of value and support composition/decomposition of complex aggregate **Transactions**.
        * The lab demonstrates a **Lossless 1:1 Exchange** (where existing financial values are losslessly, transivitively, preserved when interactions occurs between the two currency systems).
        * Such an approach can be used in tandem with the items above (ostensibly gaining the benefits of greater precision or potentially allowing a Government to pay down its debts say, but *sans the inflation*).

## Python

```bash
docker build .

# sha256:c4886538f602680cb080e3106b954389227a01c92e79b
docker run -p 8888:8888 sha256:c4886538f602680cb080e3106b954389227a01c92e79b

# Open URL
##  http://127.0.0.1:8888/tree?token=1e2144dfb46570a9654f0d97ba12af68f19d194562c44b8f
```

## Resources and Links

1. https://www.sci.utah.edu/~beiwang/teaching/cs6210-fall-2016/nonassociativity.pdf
1. https://www.bls.gov/opub/mlr/2006/10/art5full.pdf
1. https://www.thoughtscript.io/papers/000000000015
1. https://www.thoughtscript.io/blog/000000000051
1. Please consult [01_Philosophy_and_Originality_Revised.pdf](./_ai_review/01_Philosophy_and_Originality_Revised.pdf) for many others.