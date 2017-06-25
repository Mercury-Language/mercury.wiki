Lists are a common data structure in Mercury, as in most functional
programming languages.

`list(T)` is a discriminated union type defined in the standard `list` module:
```mercury
:- type list(T)
    --->    []
    ;       [T | list(T)].
```

All elements of a list must have the same type T.

`[]` denotes the empty list, also pronounced "nil".

If you have an element `X` and another list `Xs` then `[X | Xs]` is a
list with `X` at the head of the list, followed by the tail of the list
`Xs`.  The `[|]/2` constructor is pronounced "cons".

List terms are written as comma-separated terms between square brackets.
`[a, b, c]` is short for `[a | [b | [c | []]]]`.

You can write multiple comma-separated values before the vertical bar.
`[a, b, c | Tail]` is short for `[a | [b | [c | Tail]]]`.

The `list` module has a lot of useful operations on lists.
We'll look at a few of them now, and consider how they are implemented.


length
------

The `list.length/1` function return the lengths of a list;
there is also a predicate version. They are declared as:
```mercury
:- func length(list(T)) = int.

:- pred length(list(T), int).
:- mode length(in, out) is det.
```

We can implement the function straightforwardly:
```mercury
length([]) = 0.
length([_X | Xs]) = 1 + length(Xs).
```

That works, but there is a small problem. Each call to `+` cannot proceed
until both its arguments have been computed. To compute the right operand
we make a recursive call to `length/1`. For each element in the list,
the call stack will grow by one stack frame. For a very long input list,
the program may run out of stack space and crash.

Fortunately, there is a simple solution. We can take advantage of the
associativity of addition and write the function in an "accumulator
style", where we evaluate the addition first and make the recursive
call afterwards.

```mercury
length(Xs) = Len :-
    length_acc(Xs, 0, Len).

:- pred length_acc(list(T), int, int).
:- mode length_acc(in, in, out) is det.

length_acc([], N, N).
length_acc([_X | Xs], N0, N) :-
    length_acc(Xs, N0 + 1, N).
```

The `length_acc` procedure is tail recursive. The recursive call (in the
second clause) is the final action before returning to its caller.
The return values of the recursive call (in this case, just `N`) will be
exactly the values, in the right order, that the current call needs to return to *its*
caller. Therefore, there is no need for the recursive call to return
to the current call; it could return the values directly to the parent
caller. In such a case, the compiler can perform tail call elimination:
the tail call will be compiled to a jump that reuses the stack frame
of the current call, and when it returns will return directly to the
current call's caller.

The accumulator version of `length/1` uses constant amount of stack
space regardless of the length of the input list.

The Mercury compiler has an option `--warn-non-tail-recursion` to help
detect non-tail recursive procedures.


append
------

Another useful operation on lists is to append them together.
This can be done
with the predicate `append(Start, End, List)`, which is true if and
only if `List` is the result of concatenating `Start` and `End`.

```mercury
:- pred append(list(T), list(T), list(T)).
:- mode append(di, di, uo) is det.
:- mode append(in, in, out) is det.
:- mode append(in, in, in) is semidet.    % implied
:- mode append(in, out, in) is semidet.
:- mode append(out, out, in) is multi.
```

There are also function versions:

```mercury
:- func append(list(T), list(T)) = list(T).
:- func list(T) ++ list(T) = list(T).
```
so you can write `[1, 2, 3] ++ [4, 5, 6]` or `append([1, 2, 3], [4, 5, 6])`.

Let's consider the implementation of the predicate. There are two cases.
Appending an empty list to another list just produces that second list.
To append a non-empty list `[X | Xs]` to another list `Ys`, we just need to
"cons" `X` to the result of appending `Xs` and `Ys`.

```mercury
append([], Ys, Ys).
append([X | Xs], Ys, [X | Zs]) :-
    append(Xs, Ys, Zs).
```

That's all there is to it.

What about all those modes?

```mercury
:- mode append(in, in, out) is det.
```

This means `append/3` can append two input lists to produce an output list,
as expected.

```mercury
:- mode append(in, in, in) is semidet.
```

Given three input lists, this mode can tell you if the third list is the
result of appending the first two lists. If not, the predicate fails,
so this mode is `semidet`. You could append two lists then compare it
with the third, but this mode avoids building the temporary list.

```mercury
:- mode append(in, out, in) is semidet.
```

For a prefix list `Xs` and a list `Zs`, this mode can produce a list
`Ys` such that appending `Xs` and `Ys` produces `Zs`. If `Xs` is not a
prefix of `Zs` then the predicate can fail, so this mode is `semidet`.

```mercury
:- mode append(out, out, in) is multi.
```

For a list `Zs`, `append/3` can generate the possible pairs of `Xs` and `Ys`
such that appending `Xs` and `Ys` produces `Zs`.
So `append(Xs, Ys, [1, 2, 3])` has these solutions:
```mercury
append([], [1, 2, 3], [1, 2, 3])
append([1], [2, 3], [1, 2, 3])
append([1, 2], [3], [1, 2, 3])
append([1, 2, 3], [], [1, 2, 3])
```
Since this mode must have at least one solution, and possibly more, its
determinism is `multi`.

```mercury
:- mode append(di, di, uo) is det.
```

In theory, you could provide two unique lists to `append/3`. Unique
means there are no other references to either list, so `append` could
destructively update them or reuse their memory cells to produce the
result, which will also be unique. Unfortunately, it doesn't work; the
result list is allocated afresh. It's also very hard to provide unique
arguments of the input arguments in the first place.

Now, is the `append(in, in, out)` procedure tail recursive?
If we rearrange the second clause a little:

```mercury
append([], Ys, Ys).
append([X | Xs], Ys, Result) :-
    append(Xs, Ys, Zs),
    Result = [X | Zs].
```

It's clear that the recursive call is not is not in a tail position. After the
recursive call returns `Zs`, we still need to produce the `Result` term.
If we could construct most of the result term first, leaving a space for the
recursive call to fill in, then we could move the recursive call into a tail
position and thus enable tail call elimination.
This is called the tail call modulo cons transformation (or last call modulo
cons), enabled by the `--optimise-constructor-last-call` option.

The `append(in, in, out)` procedure will be compiled as if it were written
something like this (if Mercury had C's `&` and `*` operators):
```mercury
% not actual Mercury code

append([], Ys, Ys).
append([X | Xs], Ys, Result) :-
    % allocate cell for Result, but fill in only X
    Result = [X | Zs],
    % call helper predicate, pass address of the second field of Result cell
    append_lcmc(Xs, Ys, &Zs).

append_lcmc([], Ys, AddrOfZs) :-
    % place Ys at location given by AddrOfZs
    *AddrOfZs = Ys.
append_lcmc([X | Xs], Ys, AddrOfZs) :-
    % allocate cell but fill in only X
    Result = [X | Zs1],
    % place Result at location given by AddrOfZs
    *AddrOfZs = [X | Zs1],
    % tail call, pass address of the second field of Result cell
    append_lcmc(Xs, Ys, &Zs1).
```

The recursive call to `append_lcmc` is in a tail position and, after tail call
elimination, this version of the `append(in, in, out)` procedure uses constant
stack space.


member
------


reverse
-------


merge sort
----------


filter
------


map
---


foldl
-----


foldr
-----


map_foldl, etc.
---------------


