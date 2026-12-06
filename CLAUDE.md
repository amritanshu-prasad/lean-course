# Lean course for first-year maths PhD students

I'm an experienced mathematician learning Lean while designing and teaching this course.

## Course
- Four weeks, two one-hour sessions per week
- Students: first-year mathematics PhD students, new to Lean
- Students use Claude Opus 5.5 to help write proofs
- Assessment: marks out of 100, 50 to pass

## Learning goals
By the end, a student should be able to:
1. Check whether a mathematical theorem is correctly formulated in Lean
2. Check that a proof (often written by AI) is genuinely certified by Lean,
   i.e. no `sorry`, no extra axioms, and the statement means what it should
3. Write simpler proofs themselves

## Working rules
- This is a Lean 4 + Mathlib project. Run `lake build` after changing any .lean file,
  and don't call a file finished until it compiles.
- Student exercises use `sorry` deliberately; keep a separate solutions file for each.
- Explain Lean concepts in terms a working mathematician would recognise.