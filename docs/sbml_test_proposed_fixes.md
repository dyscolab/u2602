# SBML import: unresolved proposals

From the BioModels test run in
`biomodels-test/results/BioModels_in_SimBio_test_run_results.md` (2026-12-01,
2,549 models, SimBio 1.3). Each item is independent. The numbers are the original
ones; the missing numbers are done or dismissed.

| # | Item | Models | Where | Needs |
| --- | --- | --- | --- | --- |
| 8 | Compartment sizes other than 1 | 229 | simbio | A decision on the design |
| 12 | Events | 138 | poincare, then simbio | A design |
| 16 | NaN in the Jacobian when an exponent is a parameter | 1 | peixoto | A decision on where to fix it |

Out of scope: `piecewise`, the `fbc`, `qual`, `groups` and `comp` packages (274
models), and `delay` (6 models, needs a delay differential equation solver).

## 8. Compartment sizes other than 1 (229)

SBML rate laws give amount per time. A species with `hasOnlySubstanceUnits=false` is a
concentration, so `d[S]/dt = rate / V`. The importer does not divide by the volume, so
it rejects compartments whose size is not 1.

**Proposal:** keep the compartment size as a `Parameter`, and import each species as a
small variable type that remembers its compartment. Reactions become
`AbsoluteRateLaw`s, which divide each species' contribution by the size of its
compartment. Convert initial amounts to concentrations where needed.

**Decision needed:** how to represent species.

- **Variable type that remembers its compartment (recommended).** Species keep their
  names (`Model.A`), so code that uses imported models keeps working.
- **simbio `Species` inside `Compartment`s.** Closer to a model written by hand, but
  species move to `Model.cytosol.A`, which breaks that code.

## 12. Events (138)

poincare has no model-level events; it only accepts `scipy_events.Events` when solving.

**Proposal:** add an event node (trigger and assignments) to poincare, compiled into
root functions and state resets. Then import SBML events that have a persistent,
initially true trigger and no delay or priority. This is the largest item and needs a
design discussion first.

## 16. NaN in the Jacobian when an exponent is a parameter (BIOMD0000000937)

The exponents are parameters (`n1 = 8.0`), so peixoto's Jacobian contains
`x**n1*n1/x`, which is 0/0 at x = 0. Replacing `n1` by its value before evaluating at
x = 0 gives the correct 0.

**Decision needed:** make that replacement in peixoto, or only in its test
(`biomodels-test/test_peixoto.py`).

**Optional, in peixoto:** convert whole-number float exponents to `Integer` when
translating to SymPy. The SBML import already does this, but models written by hand
with `x**2.0` still give NaN at x = 0.
