# tahil examples

Worked examples for tahil: each one shows a small input with a exdate guard problem and the exact report it produces.

## Example 1

```
$ tahil sample1.txt
tahil: event 1: warn (exdate guard)
```

Exit status: 1.

## Example 2

```
$ tahil sample2.txt
tahil: event 2: fix (exdate guard)
```

Exit status: 1.

## Example 3

```
$ tahil sample3.txt
tahil: event 3: ok (exdate guard)
```

Exit status: 0.

