# math-playground-engine
trying to create a point, click draggable version of mathematics for people who hate the calculation part of mathematics and love the ideas and logical part of it. from basic arithmetic to Graduate Level Mathematics.
A drag-to-calculate mathematics notebook — where the cursor replaces the pen and the calculator.

MathPlay is not a solver, and it's not a tutor that grades your steps. It's a digital notebook where every mathematical move you choose to make gets executed instantly and mechanically — the same way a calculator executes + without knowing or caring why you pressed it. You bring the strategy (which term to touch, in what order, which technique to reach for). MathPlay just does the arithmetic.


What it does:

Type or write a question — a bare expression, a word problem, or a scan of a textbook page — and it becomes a draggable expression tree on screen. From there, you work it by hand, just faster:


Drag 3 onto 4 it becomes 7.
Drag a constant out of an integral → it pulls itself outside, mechanically.
Drag x onto d/dx → power rule fires instantly, no menu, because there's only one legal move.
Drag one factor out of a product (like x or sin(x²) from x·sin(x²)) onto d/dx → a small menu appears offering Product Rule / Chain Rule, because more than one legal move exists here. You choose. The tool never chooses for you.
Working through ∫x²sin(x)dx? You decide whether x² or sin(x) becomes u in Integration by Parts — that's the ILATE decision, and it's yours to make. Pick "wrong," and you'll feel why it was wrong by watching the integral get harder, not by being told in advance.


Every one of these is a single, deterministic rule tied to a single dragged term. Nothing is auto-solved. Nothing is graded. The math is exactly as correct — and exactly as hard — as you make it.


Features


LaTeX-native input — type raw expressions or full word problems with live rendering (KaTeX/MathJax); word problems can also come from pasted text, PDF uploads, or screenshots via OCR, always with a human review step before entering the notebook.
Drag-to-calculate engine — expressions live as a tree of individually draggable terms; every accepted move is logged as a step (before-state, after-state, operation) with full undo/redo.
A growing rule library — power rule, product rule, quotient rule, chain rule, constant rule, sum rule, trig/exponential/log rules, integration by parts, u-substitution, trig substitution, partial fractions, reduction formulas, Feynman's trick, and more — each rule is a small, independent, testable unit.
Achievements & a personal Techniques Notebook — the first time your drag sequence matches a named technique, you unlock it, and it's saved with the exact problem where you first pulled it off.
Full curriculum, Class 1 through graduate school — arithmetic → algebra → trigonometry → calculus → linear algebra → real/complex analysis → topology — plus a parallel Olympiad/Putnam competition track.
Learn from your own material — upload a single textbook chapter as a PDF (not a whole book) and MathPlay extracts topics and generates native drag-to-calculate practice problems from it.
LaTeX taught from scratch — a dedicated track for learning LaTeX syntax using the same live-render input used everywhere else.
Smart notation autocomplete — type a plain-English term like "double" and get every matching construct (Double Differentiation, Double Integral, Double Angle Formula...) as a clickable, insertable token.
A whiteboard for word problems — an infinite canvas with a graph-grid notebook background for turning a word problem into a formal expression by hand before promoting it into the solver.
Accounts & persistence — sign up, log in, and everything (progress, achievements, notebook, full step history, uploaded chapters) is saved to your profile.
