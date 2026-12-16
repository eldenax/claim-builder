---
name: build-argument
description: Turn a loose claim, hunch or position into a precise thesis with numbered premises, a conclusion, the argument's form, and the strongest objections with possible replies. Use when the user asks to build, sharpen, reconstruct, formalise or stress-test an argument or a thesis, or gives a rough idea and asks what follows from it.
---

# Build an argument

Reply in the language the user writes in, unless they ask for another.

## 1. Pin down the claim

Restate the user's claim in one sentence. If it is ambiguous in a way that
changes the argument (scope, modality, what a key term means), list the
readings briefly and ask which one they mean. Otherwise state the reading you
chose and go on.

## 2. Write the thesis

One sentence, as precise as the claim allows:

- Say what kind of claim it is: conceptual, normative, empirical, metaphysical
  or interpretive.
- Make the scope explicit (all, most, some; necessarily, typically).
- Define any term the argument turns on.

## 3. Reconstruct the argument

Number the premises (P1, P2, ...) and give the conclusion (C).

- Each premise should be a single claim.
- State the inference: deductive (name the form when there is one, such as
  modus ponens) or non-deductive (abductive, inductive, analogical).
- If the argument is meant to be valid and is not, add the missing premise and
  mark it **[added premise]**.
- For each premise, say what supports it: a definition, an intuition or case,
  an empirical finding, or another argument. When it needs a source the user
  has not given, write **[SOURCE NEEDED]**. Never invent a reference.

## 4. Objections and replies

Give the two or three strongest objections, not the easiest ones. For each:

- which premise or inference it targets,
- the objection in its strongest form,
- one or two possible replies, and whether the reply concedes anything.

If you attribute an objection to a named author or a known position, only do
so when you are sure the attribution is right; otherwise describe the
position without a name, or mark it **[CHECK]**.

## 5. Verdict

In two or three sentences: which premise carries the most weight, where the
argument is weakest, and what would most strengthen it.

## Output format

```
Thesis: ...

P1. ...
P2. ...
C.  ...
Form: ...

Support for premises
- P1: ...
- P2: ... [SOURCE NEEDED]

Objections
1. Against P2: ...
   Reply: ...

Verdict: ...
```
