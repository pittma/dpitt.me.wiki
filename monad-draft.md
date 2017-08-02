I watched Dr. Emily Reihl's Compose Conf talk<sup>1</sup> last night and a new intuition emerged.  The purpose of the talk was to explicate the categorical notion of a monad, and in it, I was able to see how a monad arises from an algebraic data type.

## Prereqs

In her talk, she first discusses `T` as a computation, and defines a monad as something that can take an `A` and lifts it to a `T(A)`, like this:

<pre>
A &rarr; T(A)
</pre>

_NB: There is another operation that comes with a monad, `extend`, but we'll skip that for now._

She goes on to use the notation of <code>&#8605;</code> to denote a "program" which contains one of these lift operations, but we can elide the `T`:
<pre>
A &rarr; T(B) = A &#8605; B
</pre>

## An ADT Monad

The canonical example used through the first half of the talk is a `List`, i.e., a function from <code>A &rarr; T(A)</code> could be, for example, a function from an `A` to a `List` of `A`'s.

Later she defines a function from `A` to <code>A + {&#8869;}</code>:
<pre>
A &rarr; A + {&#8869;}
</pre>
This should look familiar — it contains a `+` after all! It's an ADT; a sum type to be specfic. We'd write it like this in Haskell:
```haskell
data Maybe a = Nothing | Just a

f :: a -> Maybe a
```
And as we know, `Maybe` emits a monad:
```haskell
instance Monad Maybe where
  return = Just
  (Just x) >>= f = f x
  Nothing >>= _ = Nothing
```

And now you can see how our ADT becomes `T`, and we _could_ denote `f` as <code>f: A &#8605; A</code>.

---
1. [A Categorical View of Computational Effects](https://www.youtube.com/watch?v=6t6bsWVOIzs)