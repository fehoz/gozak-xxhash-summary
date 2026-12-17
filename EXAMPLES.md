# gozak-xxhash-summary examples

Worked examples for gozak-xxhash-summary: each one shows a small input with a xxhash summary problem and the exact report it produces.

## Example 1

```
$ gozak-xxhash-summary sample1.txt
gozak-xxhash-summary: digest 1: warn (xxhash summary)
```

Exit status: 1.

## Example 2

```
$ gozak-xxhash-summary sample2.txt
gozak-xxhash-summary: digest 2: warn (xxhash summary)
```

Exit status: 1.

## Example 3

```
$ gozak-xxhash-summary sample3.txt
gozak-xxhash-summary: digest 3: ok (xxhash summary)
```

Exit status: 0.

