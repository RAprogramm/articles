---
slug: signal-mutation-api-under-dual-compilation
category: api-design
lang: en
title: Designing a mutation API for reactive signals under dual compilation
subject: How the shape of a write API for reactive state is decided by the compilation model underneath it, not by taste.
case: tokio-rs/topcoat#175
status: implemented
created: 2026-07-27
updated: 2026-07-28
words: 13849
code_lines: 197
reading_minutes: 74
tags: [rust, api-design, compilers, reactivity, javascript]
translations: [ru]
---

# Designing a mutation API for reactive signals under dual compilation

> **Category:** API design.
> **Subject:** how the shape of a write API for reactive state is decided by the compilation model underneath it, not by taste.
> **Case material:** [tokio-rs/topcoat](https://github.com/tokio-rs/topcoat), issue [#175](https://github.com/tokio-rs/topcoat/issues/175), "add utility methods for signals with primitive types".
> **Length:** 13849 words, 197 lines of code. Reading time about 74 minutes; about 10 for the shortest path in 0.2.

A four-line issue: `Signal<bool>` could have a `.toggle()`. A five-minute change, unless you happen to know that the expression holding that call is compiled twice, once into Rust and once into JavaScript, out of the same piece of source text, and that nothing in the build ever checks that the two halves agree on the name. What follows is what had to be read before 72 lines could be written with any confidence, why three of the four obvious designs are unavailable before a line of code exists, and what happened when the patch was accepted on a two-word review.

## 0. Preface

### 0.1 What this article is

A design study, not a tutorial. It takes one small feature request in one framework and works out, from the code, why the obvious implementation is the wrong one and which of four candidate designs survives contact with the machinery underneath. The general lesson is portable: when a framework compiles one source text into two target languages, every API addition is constrained twice, and the constraint that decides the answer is usually not the one from the language the API is written in.

Topcoat is used throughout as case material because it makes that two-target model unusually explicit. Nothing here depends on liking that framework; the reasoning applies to any system that emits a second language out of Rust source.

**The verdict, before the reasoning.** The request is answered by per-type methods on the signal surrogate, mirrored one-for-one in the browser runtime: 72 lines of implementation, none of which touches the expression compiler. The two designs a Rust programmer would reach for first are both unavailable, and not for reasons of taste: assignment operators do not exist in this expression language, and mutable references cannot be made to work in the target language without inventing an end-of-borrow it does not have. Sections 2.3 and 2.6 work through both; section 3 states them as constraints C2 and C3. A general mapping-closure primitive is the right next step, but it belongs to its own issue rather than to this patch. Everything after this paragraph is the evidence for those four sentences.

One piece of context before anything else, because it is the premise of everything that follows. A Rust web framework that wants interactivity in the browser has two options: ship a wasm bundle and run Rust there, or compile the interactive fragments to JavaScript and ship those. Topcoat took the second road. The price is the subject of this article: two targets, one source text, and a vocabulary that has to mean the same thing in both. The payoff is that a page carries a few hundred bytes of generated JavaScript instead of a multi-megabyte binary, with no client build step. Whether that trade is worth it is not the question here. What it *costs at the API design level* is.

### 0.2 How to read it

The article is written to be read straight through, but it is also built to be entered at three different depths.

| If you want | Read |
|---|---|
| The answer, and why | Section 1, the eight constraints recapped at the end of section 3, the decision matrix in section 5, then section 14 and section 15 |
| To understand the machine | Section 2 in order, and especially the worked example in 2.5 |
| To implement it | Sections 6 through 10 |

Sections 2 and 3 are the load-bearing ones. Section 2 shows how the machine works; section 3 turns that into eight named constraints, and from there the rest of the article does little more than apply them. If you skip section 2 the constraints in section 3 will read as arbitrary rules, which is exactly the failure mode this article exists to prevent.

### 0.3 Where the information comes from

| Source | What was taken from it |
|---|---|
| The topcoat repository at upstream `main` @ `ca09033` | Every claim about behaviour. Each one is cited by file and line in Appendix A. |
| [tokio-rs/topcoat#175](https://github.com/tokio-rs/topcoat/issues/175) | The request itself, quoted in full in section 1. |
| `docs.rs` for `reactive_graph` (Leptos) and `dioxus-signals` | Prior art, sections 4.2 and 4.3. Signatures quoted from the rendered documentation. |
| The `@maverick-js/signals` README | The write API of the signal library the browser runtime is built on, section 4.5. |
| The repository's own agent skills (`commit`, `check`, `prose`, `style`) | The bar a patch is held to: commit format, the local verification commands, and the rules the documentation follows. |
| Local probes, `rustc 1.97.1` and its clippy | Three questions answered by compiling something: which of these methods the standard library has, whether the lint bar accepts a public method that ignores `self`, and whether `Deref` rescues an owned argument. Source and outcome for each in Appendix B; the commands to re-run them in Appendix C. |

Nothing here is quoted from memory. Anything that could not be verified against one of those sources is either settled by a risk entry in section 11 or flagged where it stands. Section 12 collects the questions that are the maintainer's to answer rather than the repository's.

### 0.4 What code it works with

| Item | Value |
|---|---|
| Upstream | `github.com/tokio-rs/topcoat`, branch `main`, commit `ca09033` |
| Working copy | Fork `RAprogramm/fork-topcoat`, branch `175`, one commit ahead of upstream |
| Crates read | `topcoat-runtime` (`src/`, `grammar/`, `macro/`, `browser/`), `topcoat-view` (`grammar/`) |
| Toolchain | `rustc 1.97.1 (8bab26f4f 2026-07-14)`, channel `stable` per `rust-toolchain.toml` |
| Browser runtime | `@maverick-js/signals` v6, bundled by `tsup`, tested with `vitest` |
| Date of the reading | 2026-07-27 |

Line numbers are valid at `ca09033` and will drift. Appendix A pairs every citation with the claim it supports, so a reader on a later commit can re-locate them by content.

### 0.5 Method

The order of investigation matters, because it is what kept the conclusions from being guesses, and because a reader who wants to check the work should be able to walk the same path. It went like this.

1. **Read the request, then refuse to design anything.** The first question was not "how do I add `toggle`" but "what has to be true for `toggle` to be addable at all".
2. **Find the narrowest place the answer could hide.** For a vocabulary feature, that is the expression compiler. Reading `grammar/src/expr/expr_method_call.rs` first, before anything else, turned out to answer most of the design question in fourteen lines of code.
3. **Follow one value all the way through.** A single signal was traced from the `signal` statement in a view, through the macro that binds it, through serialization into the page, through the browser scanner, into the registry, into a maverick signal, and back out into a compiled event handler. That trace is section 2.5, and it is where the non-obvious facts came from.
4. **Turn every observation into a named constraint.** Section 3. A fact that does not constrain anything is trivia and was dropped.
5. **Check the neighbours.** Only after the constraints were fixed did the survey of Leptos, Dioxus, Sycamore and the JavaScript libraries happen, so that prior art could be judged against a known set of walls rather than admired in the abstract.
6. **Verify anything checkable by running it.** Three claims that could have been left as reasoning were settled by compiling something instead. Each probe is reproduced in full in Appendix B, with its command in Appendix C, so a reader can re-run it rather than take the result on trust.
7. **Implement it, then correct the document from the implementation.** The design was written first and the patch second, which is the only order in which a plan can be wrong in a way worth recording. Where the two disagreed, the plan is corrected in place and the disagreement is stated: section 7 on the test harness, C7 on the tooling, and section 5 on what the patch actually cost.

Two rules were held throughout: no claim about behaviour without a file and a line, and no design decision without naming the constraint that forced it. Where neither was possible, the text says so out loud.

### 0.6 Glossary

The framework's own vocabulary is small but non-obvious. These six terms carry the whole article.

| Term | Meaning here |
|---|---|
| Runtime expression | The `$(...)` form inside a view. One Rust expression that gets compiled into both Rust and JavaScript. |
| Shared vocabulary | The fixed set of types and methods a runtime expression is allowed to use, because they exist on both sides. |
| Surrogate | A newtype wrapper around a real type (`BoolSurrogate` around `bool`) whose public API *is* the vocabulary for that type. Each has a mirror class in TypeScript. |
| Hydration | Turning the serialized form embedded in the HTML back into a live surrogate instance in the browser. |
| Registry | The browser-side map from signal id to live signal. It is what makes a signal declared during the server render addressable from a click handler later. |
| Dirty check | How the signal library decides whether a write is a change worth notifying subscribers about. Identity-based here, which is why constructing a new value on every write always notifies subscribers. |

### 0.7 Status

Implemented. The document was written first, as a design, before any branch existed; the patch on branch `175` then followed section 6 unchanged, and is open upstream as [tokio-rs/topcoat#214](https://github.com/tokio-rs/topcoat/pull/214). Everything the implementation contradicted is corrected where it stands rather than quietly: the test harness in section 7, the tooling in C7, the cost in section 5, and three of the risks in section 11 that the run settled. The verification output is in section 10.

---

## 1. The request in one paragraph

[tokio-rs/topcoat#175](https://github.com/tokio-rs/topcoat/issues/175) was filed on 2026-07-23 by `pikaju`, who is a maintainer of the project. The entire body is four lines:

> * a `Signal<bool>` could have a method `.toggle()`
> * a `Signal<f64>` could have `.increment()` and `.decrement()`
> * a `Signal<String>` could have `.push_str(...)`
> * etc

There are no comments, no labels, and no assignee. It reads like a five-minute change: add three or four methods to a struct. It is not, and the reason is the single most interesting property of this framework: **a runtime expression is compiled twice, once into Rust and once into JavaScript, from one piece of source text**. Any method added to the signal vocabulary must exist on both sides, must be named identically on both sides, and must mean the same thing on both sides. This document works out what that actually constrains, what the surrounding ecosystem does, and what an acceptable patch looks like.

The short version of the conclusion: the implementation is genuinely small (72 lines across two languages; the whole patch came to 234 with tests, documentation and examples), but it is small *only if* you pick the right point in the design space. Three of the four plausible designs fall away, for three different reasons: one lacks machinery that does not exist yet in the runtime, one is the wrong size, and one closes less than the whole request.

---

## 2. Why this is not a one-line change

### 2.1 What a runtime expression is

Inside a `view!` body, `$(...)` lowers through the `expr!` macro. From `crates/topcoat-runtime/macro/docs/expr.md:1`:

> The `expr!` macro compiles a single Rust expression twice: into ordinary Rust that runs on the server during the initial render, and into equivalent JavaScript that ships with the page and re-runs in the browser.

The server evaluates the expression once to produce the initial HTML. The generated JavaScript is embedded in the page (in an HTML comment for text expressions, in a `data-topcoat-on:<event>` attribute for handlers) and re-runs in the browser whenever a signal it read changes.

Because the same source text must work in both languages, only a fixed vocabulary of types and methods is allowed. `expr.md:41` calls it "the shared vocabulary". Today it covers `f64`, `bool`, `String`/`&str`, `Option`, `Result`, tuples, and `Signal` (with exactly two methods: `get` and `set`).

Here is the whole pipeline on one screen. Everything in section 2 is a zoom into one of these boxes, and the constraints in section 3 are all statements about one arrow or another.

![Pipeline diagram. One Rust expression enters the expression compiler, which emits a Rust token stream evaluated on the server and a JavaScript string embedded in the page as a comment or attribute. Both converge into the initial HTML. In the browser a scanner reads the markers, hydration produces surrogate instances, a registry maps ids to signals, a compiled handler writes back into the registry, and an effect re-runs to patch the DOM.](signal-mutation-api-under-dual-compilation-pipeline.svg)

The single fact worth carrying out of that picture: the two branches at the top are produced by one pass over one syntax tree, so anything true of the left branch has to be arranged to be true of the right one at the same moment. There is no later reconciliation step where a mismatch could be caught.

### 2.2 The surrogate model

The vocabulary is not implemented on the real Rust types. It is implemented on a parallel family of newtypes called *surrogates*, in `crates/topcoat-runtime/src/surrogate/`:

| Real type | Surrogate | File |
|---|---|---|
| `bool` | `BoolSurrogate` | `surrogate/_bool.rs` |
| `f64` | `F64Surrogate` | `surrogate/_f64.rs` |
| `str` | `StrSurrogate` | `surrogate/_str.rs` |
| `String` | `StringSurrogate` | `surrogate/string.rs` |
| `Option<T>` | `OptionSurrogate<T>` | `surrogate/option.rs` |
| `Result<T, E>` | `ResultSurrogate<T, E>` | `surrogate/result.rs` |
| `Signal<T>` | `SignalSurrogate<T>` | `surrogate/signal.rs` |

Two traits tie them together (`surrogate.rs:22-32`): `Surrogated` takes a real value to its surrogate, `Surrogate` takes it back, and each declares the other as an associated type. The pairing is one to one and the compiler enforces it, which is what lets the rest of the crate move between the two families without a lookup table.

Three macros generate the impls: `impl_surrogate!` for owned values, `impl_surrogate_ref!` for `&T -> &Surrogate` (via `ref_cast`, so it is a pointer cast, not a copy), and `impl_surrogate_mut!` for `&mut T -> &mut Surrogate`.

The surrogate is where the *restricted* API lives. `f64` in Rust has hundreds of methods; `F64Surrogate` has four arithmetic operators, six comparisons, and `Display`. That is deliberate: the surrogate's public API **is** the specification of what the expression compiler will accept, enforced by the ordinary Rust type checker rather than by a hand-written whitelist in the macro.

That last sentence is the design decision the whole crate is built on, and it is worth stopping on, because the obvious alternatives both fail. Why not simply use `f64` directly and let the macro reject the methods it cannot translate? Two reasons, and they compose.

The first is a language rule. You cannot add inherent methods to a primitive or to any type you do not own, so a vocabulary implemented "directly on `f64`" would have to be a trait. The second reason is the one that actually decides it: **a trait can only add, never subtract**. If the vocabulary were `trait Vocabulary for f64`, then `f64`'s three hundred inherent methods would still be in scope at every call site, and `count.get().sqrt()` would compile happily on the server and explode in the browser, where no `sqrt` exists on the surrogate class. A newtype has exactly the methods you gave it and not one more. It converts "the macro must remember to reject this" into "the type checker cannot express this", and the practical difference is who has to be exhaustive: a rejection list has to anticipate every method that must not translate, and it is wrong the day the standard library adds one, whereas a newtype is wrong only about methods somebody deliberately wrote on it.

The price of that choice is visible everywhere in the crate: three macros to generate the conversions, a mirror class per type in TypeScript, and a hard ceiling on how fast the vocabulary can grow. The benefit is that a mistranslation is usually not a possible program. For a system whose failures would otherwise appear only in a browser, at click time, in production, that is a good trade, and recognising it is what makes the rest of this article's constraints feel inevitable rather than arbitrary.

Every surrogate is an immutable value object. `BoolSurrogate::not` returns a new `BoolSurrogate`; `StrSurrogate::trim` returns a new borrowed surrogate. Nothing mutates in place.

### 2.3 The expression compiler

`crates/topcoat-runtime/grammar/src/expr.rs` walks a `syn::Expr` and emits two things at once: a Rust `TokenStream` and a JavaScript `String`. The dispatch table is `expr.rs:126-147`. Method calls are handled in fourteen lines, and two of them decide this issue: the JavaScript branch writes the method identifier straight into the output string (`expr_method_call.rs:26-27`), and the Rust branch quotes the same identifier back into the token stream (`expr_method_call.rs:40`). Between those two points nothing inspects it.

**There is no name mapping table.** The Rust method name is written verbatim into the JavaScript. `x.trim()` becomes `x.trim()`; `x.push_str(y)` would become `x.push_str(y)`. This is why the JavaScript surrogate classes use snake_case method names (`is_empty`, `to_owned`, `then_some`) which no JavaScript style guide would ever recommend: they are not JavaScript API design, they are a mirror of the Rust API.

The consequence for this issue: **adding a method to the vocabulary means adding the identically-named method to the Rust surrogate and to the TypeScript surrogate, and nothing else.** No compiler change is needed. That makes #175 small in code, but not easy for a newcomer: the process side described in C7 requires a rebuilt bundle and costs noticeably more effort than the code.

If you remember one thing from this section: the compiler is a transliterator, not a translator. It does not know what your method means, only what it is called.

Two more facts from the compiler that shape the design:

* Identifiers not bound inside the expression are captured from the surrounding Rust scope and serialized into the JavaScript as `const` bindings (`expr.rs:67-113`). A signal declared with `signal count = 0.0;` is bound by the view macro to `&Signal::new(count)` (`crates/topcoat-view/grammar/src/view/signal_declaration.rs:34`), so inside an expression the receiver has type `&SignalSurrogate<f64>`. Every method on the signal therefore takes `&self`.
* `syn::Expr::Assign` and `syn::Expr::AssignOp` are **not** in the dispatch table. `count += 1.0` and `count = 5.0` are rejected with "unsupported expression" (`expr.rs:146`). Mutation cannot be spelled with an operator; it has to be a method call.

### 2.4 The browser side and the write path

A signal declaration renders as an HTML comment carrying its id and its initial value (`src/signal.rs:82-109`). The browser scanner parses it (`browser/src/comment.ts:30-49`), hydrates the value into a surrogate instance, and inserts it into the registry (`browser/src/scan.ts:75`), where it becomes a [maverick-js](https://github.com/maverick-js/signals) signal (`browser/src/signal.ts:20-24`).

So the value stored in a maverick signal is a **surrogate instance** (`Bool`, `F64`, `String`), not a raw JavaScript primitive. This matters for the implementation: `toggle` cannot do `!prev`, it has to do `prev.not()`.

Generated code reaches signals through `WriteSignal` (`browser/src/surrogate/signal.ts:6-31`), the JavaScript mirror of `SignalSurrogate`. It wraps a signal id and a maverick signal and exposes four members, of which the two a compiled expression can name, `get` and `set`, are spelled exactly as in Rust. That is the parity section 6.3 turns into a table.

On the Rust side both of those methods exist under the same names, and `set` is a landmine on purpose (`src/surrogate/signal.rs:39-47`): its entire body is a panic carrying the message "expressions in which a signal is written to cannot be run server-side", and its doc comment carries the `# Panics` section that keeps clippy quiet. The message matters verbatim: C5 and the proposal in section 6 both depend on it being the same string.

This is not a defect. A write only makes sense inside an event handler closure, and `expr.rs:59-61` deliberately skips the `into_real` wrapping for closures: a closure expression is compiled to JavaScript and *never invoked* on the server. The panic catches the case where somebody wrote one outside a handler anyway. Every new write method must reproduce exactly this behaviour.

### 2.5 One expression, end to end

Everything above is machinery described in prose. This section runs one real expression through all of it and shows every artifact it produces. If you read only one part of section 2, read this one: the constraints in section 3 are all visible here as concrete strings.

The input is the counter that ships in the repository today (`examples/runtime/src/counter.rs:6,8`):

```rust
view! {
    signal count = 0.0;

    <button @click=$(|_e| count.set(count.get() + 1.0))>"increment"</button>
}
```

**Artifact 1: what the signal statement becomes.** The view macro emits two local bindings and one node. The second binding is the one that matters for everything downstream (`view/signal_declaration.rs:31-38`):

```rust
let count = 0.0;
let count = &topcoat_runtime::Signal::new(count);
```

So the identifier `count`, for the rest of the view, is a `&Signal<f64>`. The node it emits renders into the page as a marker comment carrying the id and the initial value:

```html
<!-- ::topcoat::signal({"t":"signal","id":"3f2b...","v":0.0}) -->
```

**Artifact 2: the Rust half of the handler.** `count` is not bound inside the expression, so it is captured as an external, converted to a surrogate, and given a generated name (`expr.rs:78-81`, `name_resolver.rs:93-95`). The closure body lowers method call by method call, and `+` lowers to the `Add` impl on the surrogate (`expr_binary.rs:20,50-52`):

```rust
let (__topcoat_external0,) = (Surrogated::into_surrogate(count),);
let __rust = |_e| (__topcoat_external0).set(
    (__topcoat_external0).get() + Surrogated::into_surrogate(1.0)
);
```

This value is built during the server render and then never called, because it is a closure (`expr.rs:59-61`). Its only job is to be type-checked.

**Artifact 3: the JavaScript half, generated in the same pass.** The closure parameter gets a synthetic name (`pat.rs:32`), the external gets its own (`__external0`), the literal is serialized rather than printed, and the whole thing is wrapped in an immediately-invoked function that binds the externals first (`expr.rs:84-102`):

```js
(() => {
  const [__external0] = [cx.hydrate({"t":"Signal","id":"3f2b..."})];
  return (__local0) => __external0.set(__external0.get().add(cx.hydrate(1.0)));
})()
```

Read the two artifacts side by side and the whole design falls out of them. `set` is `set` in both. `get` is `get` in both. Rust's `+` and JavaScript's `.add(` came from the same match arm in the same function. The literal `1.0` exists twice, once as a Rust value and once as JSON. **Nothing reconciles these two texts afterwards. They are correct because they were emitted together, or they are not correct at all.**

**Artifact 4: what lands in the HTML.** The event handler attribute writer prefixes the event name and puts the JavaScript in the attribute value (`src/event_handler.rs:33-40`):

```html
<button data-topcoat-on:click="(() =&gt; { const [__external0] = [ ... ] ... })()">increment</button>
```

**Artifact 5: what the browser does with it.** The scanner finds the attribute, compiles the value with `new Function`, and calls it once to obtain the actual handler (`browser/src/event.ts:13-17`):

```ts
const compile = new Function("cx", `return ${attr.value};`) as Compile;
const handler = compile(scope.runtime.context);
el.addEventListener(name, (event) => handler(new Event(event)));
```

The `cx` object is the only thing in scope inside that function (`browser/src/context.ts`), which is why every literal is written as `cx.hydrate(...)` rather than as a JavaScript literal: hydration is the only channel through which a value can enter compiled code.

**And now the point of the whole trace.** Here is what the same handler produces under the proposal in section 6:

```rust
$(|_e| count.increment())
```

```js
(() => {
  const [__external0] = [cx.hydrate({"t":"Signal","id":"3f2b..."})];
  return (__local0) => __external0.increment();
})()
```

The JavaScript contains the word `increment` for exactly one reason: the Rust method was called `increment`. Not because anything mapped it, decided it, or checked it. That is constraint C1 in section 3, and now it is not an abstract rule but a string you can see in the output.

### 2.6 Why the mutable-reference stub is still a stub

One more piece of machinery has to be understood before the design space makes sense, because it is what eliminates option D and shows why B is not a stand-in for it but a design of its own. `Ref<T>` is the browser-side stand-in for a Rust reference (`browser/src/surrogate/ref.ts`). It holds a read closure and a write closure, and its `deref_mut` is unimplemented:

```ts
deref_mut() {
	// TODO
	this.write(this.read());
}
```

It is tempting to read that as "somebody was lazy". It is worth working out why the obvious implementation does not exist, because the reason is structural and it decides the article.

In Rust, `&mut x` is a loan with a *statically known end*. The compiler knows exactly where the borrow stops, and that is the moment a write-back could be scheduled. Translate that expression to JavaScript and the end of the borrow disappears: there is no destructor, no scope exit hook, no way for the runtime to notice that the caller has finished mutating. So `deref_mut` would have to return something the caller keeps mutating, and the signal would have to guess when to notify subscribers.

There are only three ways out of that, and each is a real project. Return a proxy and trap every write on it, which means the surrogate classes stop being plain value objects. Require an explicit commit step, which means the Rust side no longer looks like Rust. Or write back eagerly on every operation, which multiplies notifications: nothing is deduplicated, so one logical mutation expressed as several operations wakes every subscriber several times.

![Two timelines and three consequences. On the left a mutable borrow in Rust runs from the reference being taken, through the mutations, to an end the compiler knows statically, which is where a write-back into the signal can be scheduled. On the right the same borrow after translation into JavaScript: the reference and the mutations carry over, the end does not, because there is no destructor and no scope exit for the runtime to notice. Below, the three ways out and what each costs: a proxy that traps every write, at the price of surrogates no longer being plain value objects; an explicit commit step, at the price of the Rust side not looking like Rust; and eager write-back on every operation, at the price of one logical change waking subscribers several times. The closing line: while a borrow cannot end, a wholly replaceable value object is the only mutation model that means the same thing in both languages.](signal-mutation-api-under-dual-compilation-borrow.svg)

That is why C3 below is not a bug report but a boundary. And it is also why the immutability of the surrogates in C4 is not an accident: **in the absence of a borrow that ends, a value object that is replaced wholesale is the only mutation model that means the same thing in both languages without a project of its own.** Once you see that, the shape of the answer in section 5 is almost forced.

---

## 3. Hard constraints extracted from the repository

Each constraint below is a fact about the code as it stands at `ca09033`, with the evidence that establishes it. These are the walls of the design space.

**C1. Method names are shared verbatim between Rust and JavaScript.**
`grammar/src/expr/expr_method_call.rs:27`. A method named `increment` in Rust *must* be named `increment` in TypeScript. There is no room for "idiomatic in each language".

It is worth being explicit about what violating this costs, because the answer is what gives the constraint its teeth. Suppose the Rust method is `increment` and the TypeScript one is called `inc`, as a JavaScript reviewer would reasonably request. Then: the Rust compiles. Clippy passes. The Rust tests pass. The bundle builds. The page renders correctly, because the initial render never runs the handler. The failure appears when a user clicks the button, as `TypeError: __external0.increment is not a function` in a console nobody is watching, on a button that silently does nothing. There is no build step anywhere in the pipeline that could have caught it. **In this architecture a method name is not a naming decision, it is an interface between two compilation targets**, and the only thing enforcing it is that somebody wrote the same word twice.

**C2. Mutation must be a method call, not an operator.**
`grammar/src/expr.rs:126-147` has no `Assign`/`AssignOp` arm. This kills the "just support `+=` and `!`" design outright, unless the compiler is extended.

**C3. There is no working mutable-reference write-through in the browser.**
`browser/src/surrogate/ref.ts:11-14`. `Ref.deref_mut` is the four-line stub quoted in section 2.6, marked as unfinished: it writes the value back unchanged. Any design that relies on handing the user a `&mut T` (which is how Leptos and Dioxus express signal updates, and one of the two forms Sycamore offers, sections 4.2 through 4.4) is blocked behind finishing this. Section 2.6 works out why the obvious implementation does not exist: a Rust borrow has an end the compiler knows about, and that end does not survive translation to JavaScript. This is a materially larger and riskier change than #175, and it is the single constraint that decides the outcome of section 5.

**C4. Surrogates are immutable value objects.**
`_bool.rs:22-29`, `_f64.rs:22-47`, `_str.rs:68-84`, and every TypeScript counterpart. A write is always "compute a new value, hand it to `set`". This is also what makes notification reliable: the dirty check is identity-based, and a freshly constructed instance is never identical to the previous one, so subscribers always fire. The corollary is worth stating, because section 2.6 depends on it: nothing is ever suppressed as a non-change, so the check buys reliability rather than efficiency. The library's comparison rule itself was not read in the source, so it is carried as a risk in section 11.

**C5. Server-side evaluation of a write must panic, with the existing message.**
`src/surrogate/signal.rs:44-46`. One thing here is a fact: `set` panics with exactly that string. Reusing it is a decision, taken so that a test asserting the expected message works the same way for every write method.

**C6. Rust can specialise per contained type; TypeScript cannot.**
Rust allows inherent impls on concrete instantiations (`impl SignalSurrogate<bool>`) alongside the generic `impl<T> SignalSurrogate<T>`, so `toggle` is only callable on a boolean signal and that is checked at compile time. TypeScript's `WriteSignal<T>` is a single generic class; the methods have to be present for all `T` and cast internally. The Rust type check is the real gate; the TypeScript cast is safe for everything the expression compiler emits, because such code simply cannot be generated. Outside generated code there is no such guarantee, which is why section 6.2 offers a defensive check.

**C7. The browser bundle is committed and CI diffs it.**
`.github/workflows/ci.yml:96-101` runs `yarn install --frozen-lockfile`, `yarn build`, then `git diff --exit-code -- dist/index.js`, then `yarn test`. Any TypeScript change must ship with a regenerated `crates/topcoat-runtime/browser/dist/index.js` in the same commit. Neither `yarn` nor corepack is installed on this machine (`node` is v26.4.0), which sounded like a blocker and was not: `npx yarn@1` runs it without installing anything, and `install`, `build` and `test` all succeed that way.

**C8. Clippy runs with `pedantic` at warn and CI turns warnings into errors.**
`Cargo.toml:80-83` plus `RUSTFLAGS: -Dwarnings`. Two consequences for a method whose whole body is a panic, both measured rather than reasoned (Appendix B.2):

- `clippy::unused_self` fires on a **private** `&self` method that ignores `self`, and does **not** fire on a public one. That is `avoid-breaking-exported-api`, which defaults to true. So `SignalSurrogate::set` passes today, and so will every method proposed here.
- `clippy::missing_panics_doc` **does** fire on a public method that panics without a `# Panics` section. The doc sections in section 6 are therefore not decoration; without them CI fails.

### The eight constraints in one breath

One line each, because the rest of the article uses them as addresses rather than as arguments. From section 5 onwards a design is rejected by naming a constraint and stopping, and that only works if the label brings the constraint back with it.

| | One sentence |
|---|---|
| C1 | The name is the interface; get it wrong and it fails silently, in the browser, at click time. |
| C2 | There are no assignment operators, so every mutation is a method call. |
| C3 | Mutable references do not work yet, and cannot be made to work cheaply. |
| C4 | Values are replaced, never mutated, and that is what makes change detection work. |
| C5 | A write evaluated on the server must panic, exactly like the existing one. |
| C6 | Rust checks which type a method belongs to; TypeScript cannot, and does not need to. |
| C7 | The browser bundle is committed, so any TypeScript change is also a change to a generated artifact under review. |
| C8 | The lint bar is pedantic and warnings are fatal. |

Two of these (C1, C2) come from the compiler: one from its being a *transliterator* rather than a translator, one from what its dispatch table happens to accept. Three (C3, C4, C6) come from the target language lacking something Rust has. C5 is consistency with behaviour already in the code; C7 and C8 are process. Notice that not one of them is about taste, and yet between them they will fully determine the API in section 6.

---

## 4. Prior art

### 4.1 Rust standard library

Verified empirically against the toolchain this workspace pins (`rust-toolchain.toml` says `stable`; `rustc 1.97.1 (8bab26f4f 2026-07-14)`), by compiling a probe file (Appendix B.1):

| API | Status | Note |
|---|---|---|
| `bool::toggle()` | **does not exist** | `error[E0599]: no method named 'toggle' found for type 'bool'` |
| `Cell::update(f)` | stable | takes `impl FnOnce(T) -> T`, a *mapping* closure, not `&mut` |
| `AtomicBool::fetch_not(ordering)` | stable | the closest std spelling of "toggle" |

So `toggle` has no standard-library blessing, and the std precedent for "modify in place through a handle" is `Cell::update`, which takes a pure `T -> T` function. That is a genuinely useful data point for section 5.

### 4.2 Leptos

`reactive_graph::traits::Update` ([docs.rs](https://docs.rs/reactive_graph/latest/reactive_graph/traits/trait.Update.html)) is the general mechanism:

```rust
fn update(&self, fun: impl FnOnce(&mut Self::Value));
fn maybe_update(&self, fun: impl FnOnce(&mut Self::Value) -> bool);
fn try_update<U>(&self, fun: impl FnOnce(&mut Self::Value) -> U) -> Option<U>;
```

Leptos offers **no** per-primitive sugar. Toggling is `signal.update(|v| *v = !*v)`. The design bets entirely on `&mut` write-through, which is exactly what C3 says Topcoat does not have.

### 4.3 Dioxus

`dioxus_signals::Signal` ([docs.rs](https://docs.rs/dioxus-signals/latest/dioxus_signals/struct.Signal.html)) does the opposite: it ships **extension traits per contained type**, `ReadableVecExt`/`WritableVecExt`, `ReadableOptionExt`/`WritableOptionExt`, `ReadableStringExt`/`WritableStringExt`, `ReadableResultExt`, and so on, plus operator impls (`AddAssign`, `SubAssign`, ...) for numeric signals. There is no `toggle()`.

This is the closest structural analogue to what #175 asks for: the ecosystem does accept "the signal exposes the contained type's API", and Dioxus reached that point by growing per-type surfaces. Topcoat's difference is that it can express the same thing with plain inherent impls on `SignalSurrogate<bool>` and friends, without inventing traits, because the surrogate is a concrete local type.

### 4.4 Sycamore, and the one precedent that matters most

`sycamore_reactive::Signal` ([docs.rs](https://docs.rs/sycamore-reactive/latest/sycamore_reactive/struct.Signal.html)) ships both shapes at once, and that makes it the most instructive neighbour of the three:

```rust
fn update<U>(self, f: impl FnOnce(&mut T) -> U) -> U;
fn set_fn(self, f: impl FnOnce(&T) -> T);
```

The first is the Leptos shape, borrowing mutably. The second is the `Cell::update` shape: read the current value, return a new one, no mutable reference anywhere. Sycamore also carries silent variants of both, plus `replace` and `take`.

This is the single most useful data point in the whole survey, and it is worth being clear about why. Everything up to here suggested that Rust frameworks express updates through `&mut`, which Topcoat cannot do (C3), and that the mapping-closure form was a JavaScript habit inherited from Solid. Sycamore shows that a Rust reactive library ships the mapping form deliberately, alongside the mutable one, as a first-class API. So the design that C3 leaves available is not a consolation prize forced by a missing feature: it is an established shape in the same language, chosen by people who had the mutable form too.

Keep this in mind through section 5. It is the strongest argument in favour of the mapping-closure design, which section 5 names Option B and defers rather than dismisses.

### 4.5 The JavaScript side: maverick-js, Solid, Svelte

Topcoat's browser runtime is built on `@maverick-js/signals` v6. Its README documents both write forms:

```js
$a.set(20);
$a.set((prev) => prev + 10);
```

The updater form is the idiomatic JavaScript answer to "modify relative to the current value", and it is what Solid (`setCount(c => c + 1)`) standardised. Svelte 5 runes go further and let you write `count++` because the compiler rewrites it, which is the C2 route Topcoat has not taken.

The updater form is directly usable in the implementation and is the reason the JavaScript side of this change is three lines per method.

### 4.6 Synthesis

Put the survey in one table and the pattern is easier to see than to describe.

| | General write primitive | Per-type sugar | Uses `&mut` |
|---|---|---|---|
| Rust std (`Cell`) | `update(T -> T)` | n/a | no |
| Leptos | `update(&mut T)` | none | yes |
| Dioxus | `write()` plus operators | extension traits per contained type | yes |
| Sycamore | both `update(&mut T)` and `set_fn(&T -> T)` | none | yes, optionally |
| Solid, maverick | `set(prev => next)` | n/a | n/a |
| Svelte 5 | assignment, compiler-rewritten | n/a | n/a |

Four lessons carry over.

1. There is no cross-ecosystem name for "flip a boolean signal": not one runtime in the table has such a method. `toggle` is what the operation is conventionally called in interface work, and it is what the issue asks for. Deferring to the maintainer's own wording is both correct and cheap.
2. The general primitive everyone converges on is *some* closure form. The split is not Rust versus JavaScript, it is mutable versus mapping, and Sycamore proves a Rust library can pick the mapping form on purpose.
3. Per-primitive sugar is not a hack: Dioxus ships it, and in Topcoat it costs one inherent impl per type rather than a trait.
4. Nobody in this table has a `toggle`. That is not an argument against adding one; it is a reminder that the request is for ergonomics, not for a missing capability, and ergonomics is exactly the kind of thing a maintainer is entitled to name however they like.

---

## 5. Design space

### Option A: per-type methods on the signal surrogate (the issue as written)

`impl SignalSurrogate<bool> { fn toggle(&self) }`, `impl SignalSurrogate<f64> { fn increment(&self); fn decrement(&self) }`, `impl SignalSurrogate<String> { fn push_str(&self, s: &StrSurrogate) }`, mirrored one-for-one in `WriteSignal`.

* Fits C1 through C6 without touching the compiler or the ref machinery.
* Type safety is exact: `count.toggle()` on an `f64` signal is a compile error naming the method that does not exist.
* Names mirror the contained type's Rust API where one exists (`push_str` is literally `String::push_str`), and the issue's own wording where it does not (`toggle`, `increment`).
* Cost: about 30 lines of Rust, 20 of TypeScript, plus tests and one documentation line.
* Weakness: it does not generalise. Every new convenience is a new method on both sides. That is fine at this size and would not be at ten times this size.

### Option B: a general `update` taking a mapping closure

`signal.update(|v| !v)`, compiling to `signal.update((v) => v.not())` and implemented on top of maverick's `set(prev => next)`.

* Also fits every constraint: closures are already supported by the compiler (`expr/expr_closure.rs`), and a `T -> T` mapping needs no mutable references.
* It is the more general primitive, and it is what std's `Cell::update` looks like.
* But it does not actually cover the issue. `count.update(|v| v + 1.0)` works; `name.update(|v| v + "!")` does not, because `Str`/`String` have no concatenation in the vocabulary. So B alone closes two of the three bullets and leaves `push_str` needing value-level work anyway.
* And it is a vocabulary-level decision (a new general primitive, interacting with the future `&mut` story from C3) that the maintainer should make in its own issue, not as a rider on a sugar request.

### Option C: teach the compiler assignment operators

Add `Expr::Assign`/`Expr::AssignOp` to the dispatch table so `count += 1.0` and `open = !open` work.

* This is the Svelte 5 answer and by far the nicest to write.
* It is also a change to the *language* the framework accepts, with real semantic questions: what does `=` mean for a captured non-signal external? does `+=` on a signal read-modify-write atomically? how does it interact with `&mut` when that lands?
* Wrong scope for #175 by an order of magnitude.

### Option D: finish mutable references, then mirror Rust exactly

Implement real write-through in `Ref.deref_mut`, then `SignalSurrogate::update(|v: &mut bool| *v = !*v)` in the Leptos shape.

* The most faithful to Rust, and the one that makes the vocabulary uniform in the long run.
* Blocked on C3, which is an open piece of runtime design (`// TODO` in `ref.ts`), and would be a large PR touching hydration and change detection.
* Not a prerequisite for A: `toggle` implemented as "read, compute, set" stays correct whatever happens to `deref_mut` later.

### The strongest case for the options that lose

A design study that only argues for its own conclusion is advocacy, not analysis. So before the matrix, here is the best version of each rejected option, stated as its advocate would state it.

**For C, assignment operators, the strongest argument is that it ends the naming problem permanently.** Everything difficult about this issue is naming: `toggle` has no standard-library precedent, `increment` bakes in a step of one, `push_str` drags in a borrowing wart, and every future convenience will reopen the same argument. `count += 1.0` needs no name at all. It is what a Rust programmer would write first, it needs no documentation line, and it makes the "etc" at the end of the issue evaporate, because there is nothing left to enumerate. Svelte 5 reached exactly this conclusion and rewrote its whole reactivity model around it. If Topcoat is going to keep growing this vocabulary for years, C is the option that stops the growth.

The counter is not that C is wrong. It is that C changes what the framework's expression language *is*, and that decision belongs to the person who owns the language, in a discussion of its own, with the semantics worked out (what does bare `=` mean for a captured non-signal? is `+=` one read-modify-write or two?). Answering those inside a patch that was asked for as sugar would be a hijacking.

**For D, mutable references, the strongest argument is uniformity.** Three of the four Rust neighbours in section 4 hand the user a `&mut`, because it is the shape Rust programmers already know from `Vec`, `HashMap` and every other container. A vocabulary that can express `&mut` needs no per-type sugar at all, and it makes the existing `impl_surrogate_mut!` machinery, which is already written and currently pointless, actually mean something. Every convenience method added before D lands is a method that D would make redundant.

The counter is C3 plus section 2.6: the missing piece is not effort, it is a design decision about how to model the end of a borrow in a language that has no such concept. And the sugar is not made redundant by D anyway; Dioxus has `&mut` and per-type extension traits at the same time.

**For B, the mapping closure, the strongest argument is section 4.4.** Sycamore ships `set_fn` next to `update` on purpose. B is not a workaround for a missing feature, it is a legitimate primitive, it is smaller than A, and it composes with everything. If only one thing were ever going to be added to this vocabulary, B would be the better thing.

The counter is arithmetic, not principle: B closes two of the three bullets in the issue and leaves the third needing value-level work regardless, because string concatenation is not in the vocabulary. A patch that half-answers the request and adds a new general primitive is a worse offer to a maintainer than one that fully answers the request and proposes the primitive as a follow-up.

### Decision matrix

| | **A: per-type sugar (chosen)** | B: `update` closure | C: assignment ops | D: `&mut` write-through |
|---|---|---|---|---|
| Closes #175 as filed | **yes** | partially: no string concatenation in the vocabulary | partially: same gap, and none of the named methods | partially: none of the named methods |
| Compiler change | none | none | yes | none |
| Blocked by open runtime work | **no** | no | no | yes (C3) |
| Rust-faithful naming | good (`push_str`) | good (`Cell::update`) | best | best |
| Diff size | 72 lines of implementation, 234 in total | ~40 lines | large | large |
| Risk of maintainer disagreement | **low (their own wording)** | medium | high | high |
| Forecloses future options | not technically, but see section 13 | no | partially: commits the future `&mut` semantics | no |

**Decision: Option A, exactly as the issue is written.** It is the maintainer's own proposal, it is unblocked, it is small, and it forecloses nothing: A and B and D compose, and A can be re-expressed in terms of B or D later without changing a single call site in user code.

Option B is worth raising in a comment on the issue as a follow-up, not folded into this patch. The working protocol used for this patch requires a minimal sufficient diff with no scope creep, and the repository's own `commit` skill says the same thing in different words.

### What it actually costs

"About fifty lines of implementation" is the kind of number that should never appear without a breakdown, because the implementation is rarely where the work is. The estimate is on the left, what the patch actually contains on the right, both counted as added lines. The estimate totals 162 lines; the patch came to 234.

| Artifact | Estimate | Actual | Note |
|---|---|---|---|
| Rust methods and the shared panic helper | ~35 | 53 | Four methods, four doc comments, one helper; `set` rewired to the helper |
| TypeScript methods | ~12 | 19 | Four methods, plus three imports |
| Rust unit tests | ~20 | 27 | One per method |
| Rust integration test through the macro | ~35 | 55 | New file, three cases covering four methods |
| Vitest tests | ~50 | 70 | Three behavioural cases plus the subscriber-notification test |
| Documentation | ~6 | 3 | One vocabulary line, one short paragraph |
| Example app | ~4 | 6 | Two files |
| Manifest | not foreseen | 2 | A dev-dependency added, a udeps exemption removed; see section 7 |
| Regenerated bundle and lockfile | machine-generated | 2 | Both are single-line diffs, which is the signal that no unrelated drift crept in |

The estimate was low on every hand-written artifact and roughly right on their proportions: implementation is 72 lines against 152 of tests, so under a third of the diff, exactly as predicted. That ratio is normal for a change whose entire risk lives at a boundary between two languages: the code is trivial, and the evidence that it is correct in both places is not. What the estimate missed entirely is the manifest, which is the part that no amount of reading the source could have predicted; only writing the test found it.

---

## 6. The proposed API

### 6.1 Rust

In `crates/topcoat-runtime/src/surrogate/signal.rs`, after the existing generic impls:

```rust
impl SignalSurrogate<bool> {
    /// Replaces the value with its negation.
    ///
    /// # Panics
    ///
    /// Always panics; signal writes can only occur in client-side expressions.
    pub fn toggle(&self) {
        write_in_browser_only();
    }
}

impl SignalSurrogate<f64> {
    /// Adds one to the value.
    ///
    /// # Panics
    ///
    /// Always panics; signal writes can only occur in client-side expressions.
    pub fn increment(&self) {
        write_in_browser_only();
    }

    /// Subtracts one from the value.
    ///
    /// # Panics
    ///
    /// Always panics; signal writes can only occur in client-side expressions.
    pub fn decrement(&self) {
        write_in_browser_only();
    }
}

impl SignalSurrogate<String> {
    /// Appends a string to the end of the value.
    ///
    /// # Panics
    ///
    /// Always panics; signal writes can only occur in client-side expressions.
    pub fn push_str(&self, _s: &StrSurrogate) {
        write_in_browser_only();
    }
}

/// The panic shared by every signal write evaluated on the server.
fn write_in_browser_only() -> ! {
    panic!("expressions in which a signal is written to cannot be run server-side");
}
```

`SignalSurrogate::set` should be changed to call the same helper, so the message exists once. That is a one-line refactor inside the file being edited, not scope creep.

Signature notes, each with a reason:

| Choice | Reason |
|---|---|
| `&self`, not `self` | The receiver in a compiled expression is `&SignalSurrogate<T>` (`view/signal_declaration.rs:34` binds the signal as `&Signal::new(...)`, and `expr.rs:81` maps it through `into_surrogate`). `set` already takes `&self`. |
| returns `()` | Matches `set`, matches `String::push_str`, and keeps `clippy::must_use_candidate` quiet. |
| `push_str` takes `&StrSurrogate` | A string literal in an expression lowers to `Surrogated::into_surrogate("x")`, and `impl_surrogate_ref!(str, StrSurrogate)` makes that a `&StrSurrogate` (`expr/expr_lit.rs:25-29`). Every existing string method takes `&StrSurrogate` for the same reason (`_str.rs:88`). |
| no `increment_by(n)` | Out of scope. `set(count.get() + n)` already covers it, and the issue does not ask for it. |
| no `#[inline]` | The body is a panic; there is nothing to inline. The existing `set` has no `#[inline]` either. |

A known ergonomic wart, which this patch inherits rather than introduces: `name.push_str(other.get())` will not compile. `get()` returns an owned `StringSurrogate`, the parameter is `&StrSurrogate`, and the expression compiler emits arguments by value with no auto-ref (`expr_method_call.rs:40`). `Deref` does not rescue this: the coercion applies to a reference, not to an owned value, which Appendix B.3 demonstrates. The identical limitation already applies to `contains`, `starts_with` and every other borrowing method. It should be mentioned to the maintainer, not fixed here.

### 6.2 TypeScript

In `crates/topcoat-runtime/browser/src/surrogate/signal.ts`:

```ts
toggle(): void {
	this.inner.set((prev) => (prev as Bool).not() as T);
}

increment(): void {
	this.inner.set((prev) => (prev as F64).add(new F64(1)) as T);
}

decrement(): void {
	this.inner.set((prev) => (prev as F64).sub(new F64(1)) as T);
}

push_str(s: Str): void {
	this.inner.set((prev) => new String(`${prev}${s}`) as T);
}
```

Notes:

* The updater form `set(prev => next)` is documented by maverick and avoids an untracked read. If its TypeScript signature turns out not to accept a function for a generic `T`, the fallback is the explicit `this.inner.set(f(this.inner()))`; event handlers run outside effects, so there is no tracking hazard either way. The TypeScript compiler settles the signature question at build time and the vitest suite settles the behaviour, rather than either being argued.
* `toggle` goes through `Bool.not()` rather than `!prev` because the registry stores surrogate instances, never raw primitives (`comment.ts:44`, `scan.ts:75`).
* `push_str` uses template interpolation, which calls the public `toString()` on `Str` (`string.ts:86`), instead of reaching for the `protected` field. No new public method on `Str` is needed.
* Constructing a new instance rather than mutating is what makes maverick notify subscribers. This is the same reason `set` works today.
* Import direction: `signal.ts` would newly import from `bool.ts`, `f64.ts` and `string.ts`. None of those import `signal.ts`, so no cycle is created. Worth re-checking after the edit, since `index.ts` re-exports all of them.
* Casts are safe by construction (C6): the Rust type checker will not let a `toggle()` call reach the JavaScript unless the signal really holds a `bool`. An `instanceof` guard that throws a clear error is cheap insurance and matches the style of `hydrateSurrogate` (`surrogate/index.ts:73`), but it is optional and should be offered to the maintainer rather than assumed.

### 6.3 The parity table

This is the whole patch, viewed as the interface C1 says it is. If a reviewer checks one thing, it should be that these three columns agree on every row.

| Rust method | TypeScript method | What ends up in the page |
|---|---|---|
| `SignalSurrogate<bool>::toggle` | `WriteSignal.toggle` | `__external0.toggle()` |
| `SignalSurrogate<f64>::increment` | `WriteSignal.increment` | `__external0.increment()` |
| `SignalSurrogate<f64>::decrement` | `WriteSignal.decrement` | `__external0.decrement()` |
| `SignalSurrogate<String>::push_str` | `WriteSignal.push_str` | `__external0.push_str(cx.hydrate({"t":"str","v":"!"}))` |

A note that saves a reviewer a question: none of these methods can cause a hydration mismatch. They only ever appear inside event handler closures, closures are never evaluated during the server render (`expr.rs:59-61`), and the initial HTML therefore does not depend on them at all. The server contribution of this patch is four functions that exist solely to be type-checked and to panic if somebody puts them somewhere they do not belong.

### 6.4 Resulting user-facing code

Before, from `examples/runtime/src/show.rs:8` and `counter.rs:8-9`:

```rust
<button @click=$(|_e| show.set(!show.get()))>
<button @click=$(|_e| count.set(count.get() + 1.0))>"increment"</button>
```

After:

```rust
<button @click=$(|_e| show.toggle())>
<button @click=$(|_e| count.increment())>"increment"</button>
```

Worth stating what this before-and-after does not show, because it is the point of the whole section. Both versions compile to a call on the same object through the same code path; the second is shorter, and that is the entire user-visible gain. What the reader cannot see from either line is which of them is checked end to end, and the answer is neither: the compiler copies whichever name is written, and C1 is what decides whether the copy on the far side exists.

---

## 7. Implementation plan

Ordered, each step with its acceptance criterion. Steps map onto the local development protocol (issue exists already as #175, so the branch is `175`).

| # | Step | Files | Done when |
|---|---|---|---|
| 1 | Branch from a synced `main` | - | `git checkout -b 175` off `ca09033` |
| 2 | Dependency check | `Cargo.toml`, `browser/package.json` | `cargo outdated` and the yarn lockfile reviewed for the two crates touched; no bump unless something is actually stale |
| 3 | Resolve the yarn gap (C7) | - | `yarn --version` works, via corepack or a system install; `yarn install --frozen-lockfile` succeeds in `browser/` |
| 4 | Rust surrogate methods | `crates/topcoat-runtime/src/surrogate/signal.rs` | `cargo check -p topcoat-runtime` passes; the shared panic helper is used by `set` too |
| 5 | Rust unit tests | same file, `#[cfg(test)] mod tests` at the bottom | each new method has a `#[should_panic]` test proving server evaluation is rejected |
| 6 | TypeScript methods | `browser/src/surrogate/signal.ts` | `yarn build` and `tsc` clean |
| 7 | TypeScript tests | new `browser/src/surrogate/signal.test.ts` | `yarn test` green; see section 8 |
| 8 | Rebuild the bundle | `browser/dist/index.js` | `yarn build` then `git diff --exit-code -- dist/index.js` is clean *after* staging the regenerated file |
| 9 | Compile-through test | new `crates/topcoat-runtime/macro/tests/expr.rs` | rendering a view that calls each method emits the expected JavaScript |
| 10 | Documentation | `crates/topcoat-runtime/macro/docs/expr.md`, `crates/topcoat/docs/runtime.md` | vocabulary line updated; one short paragraph on convenience writes |
| 11 | Example | `examples/runtime/src/counter.rs`, `show.rs` | both use the new methods and still run |
| 12 | Full local verification | - | every command in section 10 passes |
| 13 | Commit | - | `#175 feat: add utility methods for signals with primitive types`, with `Closes #175` in the PR body |

Step 9 deserves a note. `crates/topcoat-runtime/macro/Cargo.toml` already declares `topcoat = { workspace = true, features = ["runtime", "view"] }` as a dev-dependency **and** carries `[package.metadata.cargo-udeps.ignore] development = ["topcoat"]`, which exists precisely because there are no tests using it yet. Two things about that turned out differently once the test was written. The test is **not** pre-wired: a `view!` body containing elements expands to code that awaits, so the test has to be async, and the repository's idiom for that is `#[tokio::test]` (`crates/topcoat-view/macro/tests/render.rs`). The macro crate therefore needs `tokio` in its dev-dependencies, with the same features the view macro crate already declares. The udeps exemption did come out: with the test in place, `cargo +nightly udeps --package topcoat-runtime-macro --all-targets --all-features --locked` reports every dependency used, so it was deleted.

---

## 8. Test plan

The repository has three distinct testing idioms, and this change touches all three.

**Rust unit tests, in the file being changed.** The `style` skill puts `#[cfg(test)] mod tests` at the bottom of the file, and `src/signal.rs:220-246` is the local precedent. `SignalSurrogate::new` is `pub(crate)`, so a test inside the crate can construct one directly:

```rust
#[test]
#[should_panic(expected = "cannot be run server-side")]
fn toggle_panics_server_side() {
    SignalSurrogate::new(Signal::new(false)).toggle();
}
```

One per method. This pins C5.

**Rust integration test through the macro.** `crates/topcoat-view/macro/tests/*.rs` render a `view!` and assert on the resulting HTML string. The shape proves the half of C1 that Rust can see: the Rust side type-checks, and the emitted string carries the right name. Whether that name matches the method on the TypeScript side it neither checks nor can check; only the browser tests do, and in that sense the project has no end-to-end check of the name at all.

```rust
let html = view! { signal open = false; <button @click=$(|_e| open.toggle())>"x"</button> }
    .unwrap()
    .render(&Cx::default());
assert!(html.contains(".toggle()"));
```

Four such assertions, one per method, plus one that `count.toggle()` is a compile error would be nice but needs `trybuild`, which the workspace does not use. Skip it; the type error is self-evident and untested compile failures are not worth a new dev-dependency.

**Vitest, for the browser semantics.** `browser/src/surrogate/string.test.ts` is the precedent, and it is a regression test written against a real bug (#192), not a smoke test. The new file should assert behaviour, not implementation:

* `toggle` flips `false` to `true` and back, checked through `dehydrate()`.
* `increment`/`decrement` move an `F64` by exactly one, including across zero.
* `push_str` appends and leaves the previous value untouched (it must not mutate the old instance).
* An effect subscribed to the signal re-runs exactly once per call. This is the test that actually earns its keep: it catches a future refactor that mutates a surrogate in place and silently stops notifying.

**Manual.** `cargo run -p runtime` and click through both pages. The example change in step 11 is what makes this cheap.

Lay the four out and the gap is visible: three of them prove one side of the boundary and one proves the other, and none of them crosses it. The Rust tests establish that the name exists in Rust and that a server-side write panics; the Vitest cases establish that a method of that name behaves correctly in the browser. Nothing in the project fails when the two names stop being the same word, which is why the manual click-through is not a formality here. It is the only step in the whole plan that exercises both halves at once.

---

## 9. Documentation plan

Two edits, both small, both required by the `prose` and `style` skills (ASCII only, no em dashes, one paragraph per line).

`crates/topcoat-runtime/macro/docs/expr.md:49` currently reads:

```
- [`Signal`]: `get` and `set`.
```

It becomes a line that names the new methods and says which contained type each one needs. The surrounding bullets already follow that pattern (`bool`: `!`, equality comparisons, `then`, `then_some`).

`crates/topcoat/docs/runtime.md` explains signals in prose at lines 62 through 99. The natural place is right after the event-handler section, as a short paragraph: `set` is the general write, and a few common updates have a shorter spelling. The existing teaching examples that use `set` (lines 93, 128) should mostly stay, because `set` remains the primitive being taught; the bind-attribute example at line 128 is the one place where `toggle` genuinely reads better.

The root `README.md:75` also shows `open.set(!open.get())`. Leave it. Changing the front-page example is a separate editorial decision and invites bikeshedding on a PR that should be uncontroversial.

The through-line of these three decisions is that documentation is where a vocabulary addition becomes visible or stays invisible, and the patch chooses visible in exactly one place. The vocabulary line has to change, because it is the specification of what the compiler accepts. The prose paragraph is where a reader learns the short forms exist at all. The front page keeps teaching `set`, and that is the right default: `set` is the primitive, the new methods are sugar over it, and a reader who learns the primitive first can derive the rest.

---

## 10. Verification commands

From the `check` skill, which the repository keeps deliberately in sync with CI:

```
cargo +nightly fmt --all
cargo topcoat fmt
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features
RUSTDOCFLAGS="--cfg docsrs -Dwarnings" cargo +nightly doc --workspace --all-features --no-deps --locked
```

Because `browser/` is touched (C7):

```
cd crates/topcoat-runtime/browser
yarn install --frozen-lockfile
yarn build
yarn test
git diff --exit-code -- dist/index.js   # must be clean only after staging the rebuild
```

Because a manifest exemption may become removable (step 9):

```
cargo +nightly udeps --workspace --all-targets --all-features --locked
```

CI jobs that will run on the PR: `test`, `clippy`, `fmt`, `docs`, `features`, `wasm`, `runtime`, `pr title`. The `features` job runs `cargo hack clippy --each-feature`, which is the one most likely to catch something the default build misses; it is worth running locally before pushing if `cargo-hack` is available.

### What the run produced

Every command above was run against the finished branch. The output is reproduced below, because "the checks pass" is the kind of claim that is worth nothing without it. Two runs print the same line dozens of times; those are counted rather than repeated, and the count is marked as a count.

```
$ cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
(no output)

$ cargo test --workspace --all-features
102 lines of "test result: ok", no failures

$ RUSTDOCFLAGS="--cfg docsrs -Dwarnings" cargo +nightly doc --workspace --all-features --no-deps --locked
(no output; the target/doc directory has to be removed first, or an unrelated
 filename collision between the CLI binary and the facade crate fails the build)

$ cargo outdated --workspace --root-deps-only
All dependencies are up to date, yay!

$ cargo +nightly udeps --package topcoat-runtime-macro --all-targets --all-features --locked
All deps seem to have been used.
```

The browser half, run through `npx` as C7 describes:

```
$ npx yarn@1 --version
1.22.22

$ npx yarn@1 install --frozen-lockfile
Done in 29.93s.

$ npx yarn@1 build
ESM dist/index.js     17.64 KB
ESM Build success

$ npx yarn@1 test
Test Files  3 passed (3)
     Tests  7 passed (7)
```

The four Rust unit tests, the three compile-through tests and the four vitest cases are inside those numbers. The manual step from section 8 was run too, against the dev server rather than a release binary, because `cargo run -p runtime` cannot find an asset bundle on its own:

```
$ cargo run -p topcoat-cli -- dev          # from examples/runtime
ready on http://127.0.0.1:3000

$ curl -s http://127.0.0.1:3000/counter | grep -o 'data-topcoat-on:click="[^"]*"'
... return (__local0) => __external0.increment(); ...
... return (__local0) => __external0.decrement(); ...

$ curl -s http://127.0.0.1:3000/show | grep -o 'data-topcoat-on:click="[^"]*"'
... return (__local0) => __external0.toggle(); ...
```

That last output is the whole article in one line: the method name written in Rust arrived in the page as JavaScript, unmapped and unchecked, exactly as C1 says it would.

---

## 11. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Maintainer prefers a general `update` over per-type sugar | low | The issue is theirs and names the methods explicitly. Raise B as a follow-up comment rather than pre-empting it. |
| maverick's `set` rejects an updater function under a generic `T` | settled | It accepts it. The updater form compiles under `tsc` and the vitest cases pass, so no fallback was needed. |
| `dist/index.js` diff noise from a different yarn or node version | settled | Built on node 26 with `npx yarn@1` and a frozen lockfile; the regenerated bundle is a one-line diff, so nothing unrelated moved. |
| The library's comparison rule was not read in the source | medium | C4 and the argument in 6.2 rest on it. Settled by reading `browser/src/signal.ts` and the library's own description; if the comparison is not identity-based, wholesale replacement stops being sufficient on its own. |
| Import cycle between `signal.ts` and the value surrogates | settled | The three imports were added and the bundle builds; no cycle. |
| `clippy::pedantic` fires on the new public methods | settled | Measured in Appendix B: `unused_self` exempts exported API, and `missing_panics_doc` is satisfied by the `# Panics` sections the proposal already carries. |
| Scope creep into `increment_by`, `Signal<i32>`, `Vec` helpers | medium | The "etc" in the issue is an invitation. Decline it in this PR and say so in the PR body. |

---

## 12. Open questions for the maintainer

These went in the PR body rather than into a pre-emptive issue comment, so the patch arrived with answers proposed rather than questions asked. They are open at the time of writing.

1. `increment`/`decrement` are fixed at a step of one. Is an `increment_by(f64)` wanted, or is `set(count.get() + n)` the intended spelling for that?
2. Should the "etc" in the issue be taken up now (`Option::take`, `Vec::push`) or left for separate issues? This patch assumes the latter.
3. Is a defensive `instanceof` check in the TypeScript methods wanted, given that the Rust type system already makes a wrong call unrepresentable?
4. `push_str` has to take `&StrSurrogate` because a string literal lowers to exactly that reference, and since the expression compiler passes arguments by value it then cannot accept the result of `get()`. This affects every existing borrowing method equally. Worth its own issue?

---

## 13. Opinion

Everything up to here is evidence and inference from it. This section is neither. It is marked off so it can be disagreed with without disturbing anything else, and so that a reader can skip it and lose nothing factual.

**The weakest part of the request is `increment` and `decrement`.** `toggle` is defensible: booleans have exactly one interesting mutation, everyone outside Rust calls it `toggle`, and there is nothing to argue about. `push_str` is better than defensible, it is literally the standard-library name for the standard-library operation. But `increment` bakes a step of one into the name, and a step of one is a guess. Counters that move by one are common; counters that move by a configured step are not rare. The moment someone asks for `increment_by`, the vocabulary has two methods where `set(count.get() + n)` would have covered both, and the pair reads worse than the general form it sits beside. If I were the maintainer I would take `toggle` and `push_str` without hesitation and think for another minute about the numeric pair.

There is a second thing about those two that is easy to miss, and it has a practical edge. They work in floating point because the vocabulary's only number is `f64`, and the vocabulary's only number is `f64` because that is what JavaScript has. As long as the operation is spelled `set(count.get() + 1.0)`, the reader can see the type they are working in and knows what to expect at the top of the integer range. Spelled `count.increment()`, the type disappears from the call site, and the first person to count past `2^53` will find out about the double the hard way. A convenience method does not only shorten a call; it hides whichever part of the type the short form leaves out, and here the part left out is the one that eventually bites.

**On the long line, I would go B, then D, and let the sugar stay thin.** Sycamore's `set_fn` is the right next primitive: it is small, it needs nothing that does not already exist, and it turns "we need a method for that" into "write the expression". Mutable references, if they ever land, then subsume it. In that world, `toggle` and `push_str` survive as two-line conveniences defined in terms of the primitive, which is exactly what sugar should be. What I would avoid is the path where per-type methods keep accumulating for two years and the general primitive never gets built because the pressure for it was relieved one method at a time. This patch is worth doing; it is also the kind of patch that makes the more important work feel less urgent, and someone should say so out loud in the issue.

**On the process, the constraint that surprised me was C7.** The committed bundle means a four-line TypeScript change is also a change to a generated artifact that ships in the same commit, and a reviewer has no way to check that artifact except by rebuilding it themselves. Section 15 records what the review of this patch actually consisted of, so the honest way to put it is this: the bundle is not verified by the review, it is verified by CI rebuilding it and diffing the result, which is the only reason committing it is safe at all. The cost then falls entirely on the contributor, who needs the right toolchain to produce a byte-identical build before they can open a pull request. That is a barrier the code itself never raises.

---

## 14. What generalises

The promise in section 0.1 was that this is not really an article about one framework. Here is the part that travels, stated without reference to any of the names above.

**1. In a transliterating compiler, an identifier is a contract with no party to enforce it.** If the tool copies your method name from one language into another without a mapping table, the two copies are held together by nothing at all. A linker would catch a symbol that stopped matching; here there is no link step, no shared symbol table, and no point at which the two halves are ever compared. Rename one side and you have shipped a runtime error that no build step can see, in the one code path a server render never executes. The practical rule follows from where the enforcement is missing rather than from taste: do not let the two languages debate naming separately, and since nothing checks the match, spend a test on it, because a test is the only checker such a name is ever going to get.

**2. A restricting type beats a rejecting compiler.** Faced with "only some operations translate", the tempting design is a whitelist inside the macro. The better one is a type that has only the operations that translate, because then the host language's type checker enforces your subset for free, error messages are ordinary ones, and the failure mode is a compile error instead of a runtime surprise. The cost is a parallel type hierarchy and a conversion layer. That cost is almost always worth paying when the alternative failure surfaces in production.

**3. What you can express is bounded by what your weakest target can model.** Rust's `&mut` carries a statically known end of borrow. JavaScript has no such notion, so any API built on borrow-ends stops at the boundary. The general form: before designing an API for a multi-target system, list the host-language concepts your API depends on, then ask which of them the weakest target can actually represent. The ones it cannot are not implementation debt, they are the shape of the system.

**4. When the borrow cannot end, replace the value.** Immutable value objects plus wholesale replacement is not a stylistic preference in this setting, it is the only mutation model that means the same thing on both sides. It also happens to give identity-based change detection for free, which is worth noticing for what it is: not a bonus, but the same fact viewed from the other side. If every write produces a fresh object, then a pointer comparison is a complete change test, and the reactivity layer needs no equality of its own. An immutability chosen for style would give you that accident too, and would give it up the moment somebody added an in-place fast path for performance. An immutability forced by the second target cannot be given up, which is why it is safe to build the notification rule on top of it.

**5. Sugar and primitive are not competitors, and the order matters.** Convenience methods are cheap and safe to add, which is precisely why they are dangerous: each one lowers the pressure for the general primitive that would have made all of them unnecessary. Ship the sugar if it is asked for, but say in the same breath which primitive it is standing in for, so that the debt is recorded rather than paid off in instalments forever.

**6. The smallest change is the one that needs the most reading.** This patch is 234 lines, of which 72 are implementation, and getting to those 72 required reading a compiler, a macro, a browser runtime and a CI configuration. That ratio is the norm, not an anomaly, for changes at an interface. Budget the reading, and be suspicious of any estimate for such a change that was produced without it.

---

## 15. What became of it

Everything above was written before the patch was answered. The answer came on 2026-07-27.

The patch was approved at 10:54:09 on 2026-07-27 by `pikaju`, the maintainer who filed the issue. The review body is two words: "Thank you!". There were no line comments, no discussion comments, and no requested changes. The issue collected no comments either, in the four days it was open. Five seconds after the approval the pull request was squash-merged, and one second after that the issue closed itself on the `Closes` line in the body. The diff between the commit that was submitted and the commit that landed is empty: nothing was changed on the way in.

The checks tell a second story, and it is about the process rather than the patch. Only one job starts by itself on a pull request from a fork, the one that reads the title, and it ran three seconds after the request was opened. The other eight sat for an hour and eight minutes waiting for the maintainer to release them, then finished green in two minutes and thirty-seven seconds, first run, no reruns. C7 recorded the committed bundle as the cost an outside contributor pays on every runtime change. The wait is the other half of that cost, and it is not in C7 because it is not visible from the source.

Release followed the same day: the release pull request merged at 18:05:41 and `v0.5.0` was published at 18:13:44. From the issue being filed to a published release is four days and eight hours. An hour and twenty-seven minutes of that is the stretch from the pull request being opened to it being merged, and more than an hour of that stretch is the wait for permission to run the checks.

None of the four questions in section 12 were answered. The follow-up issue for the mapping-closure primitive that section 5 recommended was not filed and does not exist; the only place that recommendation is now written down is the body of a merged pull request, which is not a place anybody reads. Nothing the patch touched has been modified since, while four larger features landed in the same window: the quiet around this corner of the code is not a project standing still.

What this settles for the study is one finding, and it is negative. C1 says a method name here is an interface between two compilation targets, enforced by nothing except somebody writing the same word twice. The way this patch was accepted is the demonstration: nine green checks and a two-word approval, with no line-level review at any point. A patch that spelled the method one way in Rust and another way in TypeScript would have travelled the identical path and been released the same evening. Everything else the study claimed came through untouched, which is not the same thing as confirmed. The expression compiler was never opened, the mutable-reference stub is still a stub, and the eight constraints stand where they stood, unchallenged by anybody but the author. Silence is not agreement with the reasoning. It is the absence of the event in which the reasoning could have been shown wrong.

---

## Appendix A: evidence index

Every load-bearing claim in this document, with the file and line that establishes it, at upstream `ca09033`.

| Claim | Evidence |
|---|---|
| Method names pass verbatim from Rust to JavaScript | `crates/topcoat-runtime/grammar/src/expr/expr_method_call.rs:26-27,40` |
| Assignment operators are not supported | `crates/topcoat-runtime/grammar/src/expr.rs:126-147` (no `Assign` arm), error at `:146` |
| A signal binds as `&Signal<T>` inside a view | `crates/topcoat-view/grammar/src/view/signal_declaration.rs:34` |
| Captured identifiers become surrogates | `crates/topcoat-runtime/grammar/src/expr.rs:81` |
| Closures are not evaluated on the server | `crates/topcoat-runtime/grammar/src/expr.rs:59-61` |
| Server-side writes panic | `crates/topcoat-runtime/src/surrogate/signal.rs:39-47` |
| A signal serializes as `{t:"Signal", id}` | `crates/topcoat-runtime/src/surrogate/signal.rs:53-69` |
| Hydration builds a `WriteSignal` from the registry | `crates/topcoat-runtime/browser/src/surrogate/index.ts:65-69` |
| The registry stores hydrated surrogate instances | `crates/topcoat-runtime/browser/src/comment.ts:44`, `scan.ts:75` |
| `Ref.deref_mut` is an unimplemented stub | `crates/topcoat-runtime/browser/src/surrogate/ref.ts:11-14` |
| Surrogates are immutable value objects | `crates/topcoat-runtime/src/surrogate/_bool.rs:22-29`, `_f64.rs:22-47` |
| String literals lower to `&StrSurrogate` | `crates/topcoat-runtime/grammar/src/expr/expr_lit.rs:25-29` |
| String methods take `&StrSurrogate` | `crates/topcoat-runtime/src/surrogate/_str.rs:88,94,100` |
| `Str.toString()` is public | `crates/topcoat-runtime/browser/src/surrogate/string.ts:86` |
| The committed bundle is diffed by CI | `.github/workflows/ci.yml:96-101` |
| Clippy pedantic is on, warnings are errors | `Cargo.toml:80-83`, `.github/workflows/ci.yml:20-22` |
| The macro crate already dev-depends on the facade | `crates/topcoat-runtime/macro/Cargo.toml`, `[dev-dependencies]` and the udeps ignore |
| The vocabulary lists `Signal`: `get` and `set` | `crates/topcoat-runtime/macro/docs/expr.md:49` |
| Current example spellings | `examples/runtime/src/counter.rs:8-9`, `show.rs:8` |
| Public `&self` methods are exempt from `unused_self` | Measured, Appendix B.2 |
| A panicking public method needs a `# Panics` section | Measured, Appendix B.2 |
| An owned argument does not coerce to a reference parameter | Measured, Appendix B.3 |

## Appendix B: probes

Three questions were settled by compiling something rather than by reasoning about it. Each was run on 2026-07-27 with `rustc 1.97.1` and the clippy that ships with it.

### B.1 Does the standard library have these methods?

Run on 2026-07-27 with `rustc 1.97.1`:

```rust
use std::cell::Cell;
use std::sync::atomic::{AtomicBool, Ordering};

fn main() {
    let b = true;
    b.toggle();                        // error[E0599]: no method named `toggle`
    let c = Cell::new(1u32);
    c.update(|v| v + 1);               // compiles
    let a = AtomicBool::new(true);
    a.fetch_not(Ordering::Relaxed);    // compiles
    println!("{b} {} {}", c.get(), a.load(Ordering::Relaxed));
}
```

With the `toggle` line removed the program compiles and prints `true 2 false`, confirming that `Cell::update` and `AtomicBool::fetch_not` are stable on this toolchain and that `bool::toggle` is not.

### B.2 Does the lint bar accept a public method that ignores `self`?

A crate carrying the same lint configuration as the workspace (`pedantic` at warn), with one public and one private method of the shape every proposed write method has:

```rust
pub struct Surrogate(bool);

impl Surrogate {
    pub fn toggle(&self) {
        panic!("client only");
    }

    fn hidden(&self) {
        panic!("client only");
    }
}
```

Clippy reports `unused_self` for `hidden` and says nothing about `toggle`, which is `avoid-breaking-exported-api` at work. It also reports `missing_panics_doc` for `toggle` until a `# Panics` section is added, after which the crate lints clean. That is why the proposal in section 6 carries those sections on every method: they are required by the bar, not stylistic.

### B.3 Does `Deref` rescue an owned argument?

The question behind the `push_str(other.get())` wart: when a parameter is a reference and the argument is an owned value that derefs to it, does the coercion apply?

```rust
struct Borrowed(String);
struct Owned(String);

impl std::ops::Deref for Owned {
    type Target = Borrowed;
    /* ... */
}

fn takes(_: &Borrowed) {}

fn main() {
    let owned = Owned(String::from("x"));
    takes(&owned); // fine
    takes(owned);  // error[E0308]: expected `&Borrowed`, found `Owned`
}
```

It does not. Deref coercion applies to a reference, never to an owned value. Since the expression compiler emits arguments by value (`expr_method_call.rs:40`), a borrowing parameter can only ever receive a literal or another borrow.

## Appendix C: reproducing the findings

Appendix A says where each claim lives. This appendix says how to re-derive it on a later commit, when the line numbers have moved. Run from the repository root.

| Claim | Command |
|---|---|
| Method names pass through verbatim | `rg -n 'write!\(js, "\.\{method\}' crates/topcoat-runtime/grammar/src` |
| No assignment operators in the vocabulary | `rg -n 'syn::Expr::' crates/topcoat-runtime/grammar/src/expr.rs` and look for a missing `Assign` |
| Signals bind as a reference | `rg -n 'Signal::new' crates/topcoat-view/grammar/src` |
| Writes panic on the server | `rg -n 'cannot be run server-side' crates/topcoat-runtime/src` |
| The mutable-reference stub | `rg -n 'deref_mut' crates/topcoat-runtime/browser/src` |
| Surrogates never mutate | `rg -n 'pub fn' crates/topcoat-runtime/src/surrogate/_bool.rs crates/topcoat-runtime/src/surrogate/_f64.rs` |
| The registry holds hydrated surrogates | `rg -n 'registry.insert\|hydrate' crates/topcoat-runtime/browser/src` |
| CI diffs the committed bundle | `rg -n 'dist/index.js' .github/workflows/ci.yml` |
| The vocabulary as documented | `rg -n 'Signal' crates/topcoat-runtime/macro/docs/expr.md` |

The three probes in Appendix B are self-contained; each is re-run by pasting its source into a scratch crate and running one command:

| Probe | Command |
|---|---|
| B.1 standard library | `rustc --edition 2024 probe.rs` |
| B.2 lint bar | `cargo clippy` in a crate whose manifest carries `[lints.clippy] pedantic = { level = "warn", priority = -1 }` |
| B.3 owned argument | `rustc --edition 2024 --crate-type bin probe.rs` |

To see the generated JavaScript for yourself, which is the fastest way to internalise section 2.5: run `cargo run -p runtime`, open the counter page, and read the `data-topcoat-on:click` attribute in the browser inspector. Every claim in section 2 is visible in that one string.

## Appendix D: what this patch deliberately does not do

Recorded so that a reviewer can see the boundary was chosen rather than missed.

* No `update`/`with` closure primitive on signals (Option B). Separate issue.
* No assignment or compound-assignment operators in the expression grammar (Option C).
* No mutable-reference write-through, and no change to `Ref.deref_mut` (Option D).
* No `increment_by`, no integer signals, no `Vec`/`Option` signal helpers.
* No change to the README front-page example.
* No fix for the by-value argument passing that prevents `push_str(other.get())`.
