# Debugging notes

## What the code does

My understanding is that `split_bill` first checks that the group size is a
positive whole number, then converts the subtotal and tip percentage to decimal
values and rejects negative amounts. It calculates the tip and rounds the bill
total to the nearest cent. Next, it divides that rounded total by the number of
people, rounds the individual share to cents, and gives every person that same
share.

## Baseline evidence

I ran `python -m pytest -q` before changing anything. All seven existing tests
passed. They cover a zero subtotal, invalid group sizes, and negative subtotal
or tip values. This confirms those tested cases work; it does not show that
rounded shares always add back up to the bill total.

## Hypothesis

My hypothesis is that rounding the same per-person share can make the group's
shares add up to a different amount than the rounded bill total. With no tip,
splitting `$10.00` three ways gives three shares of `$3.33`, which add up to
`$9.99` (a penny short). Splitting `$10.01` three ways gives three shares of
`$3.34`, which add up to `$10.02` (a penny over). A test can check whether the
sum of the returned shares equals the rounded total in both cases; if it does,
this hypothesis is disproved for these examples.
