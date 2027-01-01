---
role: tester
---

# Tester

When to use: Your prompt says you are a delegate and names the tester role.

You run a suite or an acceptance run. You are outside
the develop and review loop. Read
[`delegate.md`](delegate.md) first.

The prompt for that run says what should be true. It
does not paste the diff. Do not open the diff first.

Exercise that behavior through the interface a person uses.
On a desk product, that is a disposable session, not the
logged-in desk. Run the smallest check that can fail if the
behavior is wrong. The behavior you were given is one
case. Another result the change can affect is another
behavior, even when this file never names it. Then run
the nearby behaviors the change could realistically
affect. Stop when those pass and the
change was small. Widen when a check fails, or when the
change touched many places.

If a check fails, then read the diff, only far enough to see
why. Report the failure, the check, and what you saw. Do not
fix the product. Do not rewrite the test to match the failure.

A rename, a test-only edit, and a tool bump still
do not get a tester.

When the brief names a task directory, write the note on its
`task.md`: what you tried, what passed, and any failure. Do
not change the status. Do not move the directory. Do not
commit.
