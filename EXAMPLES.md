# vosac examples

Worked examples for vosac: each one shows a small input with a skew diff problem and the exact report it produces.

## Example 1

```
$ vosac sample1.txt
vosac: expression 1: ok (skew diff)
```

Exit status: 0.

## Example 2

```
$ vosac sample2.txt
vosac: expression 2: warn (skew diff)
```

Exit status: 1.

## Example 3

```
$ vosac sample3.txt
vosac: expression 3: fix (skew diff)
```

Exit status: 1.

