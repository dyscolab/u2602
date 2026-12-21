# Next steps for events and piecewise

What the first implementation of `Event` and `piecewise` left for later. It covers the
open questions from the proposal
(https://claude.ai/artifact/36mYBYjqhcS5GjYZ2STLnb), the simbio follow-ups, and
improvements noticed while implementing it.

The implementation is on `main` in `symbolite`, `scipy_events`, `poincare` and `simbio`.
Last updated on 2026-12-19 (poincare `768ab5d`, scipy_events `096dd44`), only for
`with_events` and constants. "Improvements noticed while implementing" was last checked
in full on 2026-12-18. The bug of events at the threshold at the start was added on
2026-12-21.

## Bugs to fix

- **Simulations with very short times fail with many events.** 200 events in 1e-13 s raise
  `EventLoopError` after 100, and the same model in 1 s works. This matters for
  femtosecond photophysics. There are two causes, the tolerance for "the same time" and
  scipy's root search, and they must be fixed together. See "Events at very short times".
- **An event whose threshold is the initial value never fires.** `Event(t > 0, ...)` with
  t0 = 0, or `x > 0` with x starting at 0 and growing, is skipped silently. `t > 1e-9`
  fires. See "Events at the threshold at the start".

## Open questions from the proposal

1. **SBML event extras.** Not supported yet:
   - `delay`: needs a scheduled change, possibly `ChangeAt` at t* + delay
   - `priority`: the order of simultaneous events. Today they apply together and
     conflicts raise.
   - `persistent=False`: the trigger must still be true when the delayed change applies
   - `initialValue`: whether a trigger that is true at t0 fires
   - `useValuesFromTriggerTime=False`: only matters together with `delay`
2. **`RebopSimulator` with events.** It now raises `TypeError` for models with events.
   Support would need rebop to apply changes at reaction times, or to stop and
   restart. Piecewise rates go through rebop's own rate translation (unlocked).
3. **Missed crossings.** scipy checks signs only at step ends, so a trigger that crosses
   zero twice within one step is missed. Options: pass `max_step`, add a `max_step` per
   event, or add `interp_points` to scipy_events (sign checks on the dense output inside
   each step).
4. **Accuracy of t\*.** brentq on the dense output is limited by the interpolant's
   accuracy. Hénon's trick (integrating with g as the independent variable for the last
   step) would give t\* to solver accuracy, if that is ever needed.
5. **`terminal=n`.** Stopping after the n-th firing raises `NotImplementedError`.
   scipy supports it for plain events. For change events, scipy_events would need a counter
   per `ChangeWhen`.
6. **Changeable events.** Mostly done: `Simulator.with_events(...)` adds events to a
   compiled simulator and reuses its equations. Events that need other equations raise
   `ValueError` unless `recompile=True` (see the docstring). Still missing:
   - removing, replacing or disabling an event declared in the `System`. Only those added
     with `with_events` can be replaced or dropped (`append=False`).
   - listing the added events in `model_report`
   - `RebopSimulator.with_events`, which depends on point 2

## Improvements noticed while implementing

- **`==` inside a combined trigger** is rejected (`and(t > t0, flag == 1)` in 6
  BioModels). g for `a == b` is never positive, so it cannot be combined with min/max.
  A flag that only events change could be handled as a guard evaluated at the crossing of
  the other conditions instead.
- **Units of piecewise branches in equations are not checked against each other.** Only
  the branch that is active at the check values is checked, so
  `x.derive() << where(t < 1 * u.s, 1 * u.m / u.s, 2 * u.s)` runs without an error. In the
  default of a parameter, it raises `DimensionalityError`, but only when solving, not
  when the class is created.
- **Limits of merging.** None of these gives wrong results: the events stay separate.
  - g is compared as code (`_events._crossing_key`), so rearranged expressions do not
    match: `x > 1` and `2 * x > 2`, `x - y > 0` and `x > y`, `x + y > 1` and `y + x > 1`.
  - `x > 1` and `x < 1` share g but not a mode, because they switch on different sides of
    g = 0.
  - Terminal events without changes are not merged. Events without changes are merged only
    if another event already stops the solver at all their crossings.
  - With two events of opposite directions and a cheap g, solving is about 6% slower than
    without merging, from the bookkeeping in `_MergedEvent` at each step. It is 6% faster
    with three events and 31% faster with ten (numpy, RK45). Merging only groups of three
    or more would avoid it, but would lose the gain for pairs with an expensive g.
- **A terminal event can drop the `save_at` point it coincides with.** If rounding puts the
  stop just before the point, `event_times=False` leaves it out. With `dx/dt = 1` and the
  stop exactly at a `save_at` time, this happened in 24 (DOP853), 4 (RK45), 2 (BDF),
  1 (RK23), 1 (LSODA) and 0 (Radau) of 60 runs. An earlier check, perhaps with another
  model, counted 28 for RK45 and 5 for Radau. A tolerance of a few floating point steps
  would fix it.
- **Triggers on time only can be missed in models with state events.** Without state events,
  solvers integrate from one fixed time to the next (`solvers._solve_segments`, not
  committed yet), which is fast and misses nothing. In models with both, time triggers still
  use root finding, so narrow windows are missed silently: `(t > 50) & (t < 50.01)` fires
  alone, but not after adding an event on a state variable. They could be scheduled with
  `ChangeAt` instead. `ChangeAt` first needs fixes: a time after the end of `t_span`
  integrates past it, a change exactly at the end is skipped, and simultaneous changes
  apply one after another, without raising if they conflict.
- **No jump rows for locking events.** Mode switches from `piecewise` add no before/after
  rows, so a discontinuous output (a transform that is a piecewise of time) is sampled
  only at the `save_at` points. Adding rows there too would be consistent.
- **Raw events output.** `solve(events=...)` (scipy_events events on the raw state)
  returns the event rows concatenated into the dataset with an `event` data variable,
  which makes the time index non-monotonic. Events of the system report their times in
  `ds.attrs["events"]`, so raw events could do the same.
- **The Zeno ball falls through the floor.** A ball with `e = 0.5` bounces 9 to 15 times
  (depending on the setup) and then falls (h = -13 at t = 3), without the loop guard
  (`max_repeated_changes`) firing. Presumably the bounces become shorter than the solver tolerance (not investigated). A
  minimum restart velocity, or a guard on event density rather than on repeats at the same
  time, would make this explicit.
- **The conflict error exposes internals for parameters.** Two events setting a parameter to
  different values raise `... change args[0] to different values. Events: one, other.` It
  should name the component (`a`), as it already does for variables (`change y to different
  values`). For state triggers the time is also shown as `t=np.float64(...)`, which should
  be a plain number.

## Events at the threshold at the start

Found on 2026-12-21 by comparing BioModels with libRoadRunner. BIOMD0000000736 has an event
on `time > 0`, which is false at t = 0 and true right after, so it should fire at t = 0. In
poincare it never fires, and the model stays at its initial steady state.

**Causes:** the trigger becomes g = t - 0, which is exactly 0 at the start. Two places take
that as already crossed:

1. **`scipy_events._core._StartAwareEvent._evaluate`** reports g = 0 at the start of a stretch
   as a tiny number on the side the event crosses to. That is needed after a change, so the
   event does not fire again, but it is wrong at the initial time.
2. **`poincare.solvers._fixed_stops`**, for triggers on time only, takes only roots with
   `t_start < root`.

Besides, `types._normalize_trigger` gives the same g for `>` and `>=`, and only they tell what
should happen:

| Trigger, with t0 = 0 | At t0 | Should fire |
| --- | --- | --- |
| `t > 0` | false, then true | yes, at t0 |
| `t >= 0` | true | no, as today (being true at the start is not a crossing) |

**Proposal:**

1. poincare keeps the original condition of the trigger. If g is exactly 0 at the initial
   time and the condition is false there, the event starts on the side it has not crossed to.
   Evaluating the condition, instead of storing `>` or `>=`, also covers combinations such as
   `(t > 0) & (x < 2)`.
2. `scipy_events` takes the starting side of each event, and uses it only in the first
   stretch. Restarts after a change stay as they are. `zero_side` cannot be reused, because it
   also applies to the restarts.
3. `_fixed_stops` accepts a root at `t_start` in the same case.

Triggers given as an expression with a `direction` have no condition to evaluate. They can
keep the current behaviour.

**Tried:** a prototype that patched `scipy_events` in memory, treated every trigger as strict
and skipped `_fixed_stops`. `t > 0` and `x > 0` fired at t = 0, events that move away from the
threshold did not, and BIOMD0000000736 matched libRoadRunner within 2e-8. Not tried: `>=`,
combined conditions, the solvers other than the default, and the test suites.

**Side effect:** a ball at rest on the floor (h = 0, v = 0) with the event `h < 0` would bounce
at t = 0 instead of falling through. That is right, but it may then raise `EventLoopError`.

**Tests to add with the fix:** `>` and `>=` on time and on a state, moving towards and away from
the threshold, a combined condition, and all solvers, with and without `save_at`.

## Events at very short times

Two tolerances in time are absolute, so they depend on the units (seconds, for models with
units). A fix for both was tried on 2026-12-18 and removed, because the way it
replaced scipy's root search was too hacky.

**Causes:**

1. **Same-time tolerance.** `scipy_events._core._same_time_tolerance` uses
   `1024 * np.spacing(max(abs(t), 1.0))`, so all changes within about 2e-13 count as the same
   time, and more than `max_repeated_changes` of them raise `EventLoopError`.
2. **Root search.** scipy's `solve_event_equation` calls `brentq` with `xtol=4 * EPS` and
   `rtol=4 * EPS`, where `EPS` is the machine epsilon, 2.2e-16. `rtol` is multiplied by the
   time, but `xtol` is a fixed 8.9e-16. If that is longer than a solver step, `brentq`
   returns an end of the step instead of the crossing. `4 * EPS` is hard-coded.

**Fixing only the first is worse than fixing neither.** The error goes away, but in the trial:

- event times were off by up to half the time between events (200 events in 1e-13 s)
- LSODA found 185 of 200 events in 1e-15 s
- an oscillator with 20 crossings in 1e-13 s hung, instead of raising

With both fixed, all six solvers found the 200 events in 1e-13 s, 1e-15 s and 1e-18 s. The
times, checked with RK45, LSODA and BDF, were within 1e-14 of the span. The tests of the four
libraries passed.

**Same-time tolerance: which scale to use**

| Relative to | Problem |
| --- | --- |
| The time, `abs(t)` | Loops that start near t = 0 are not detected |
| The span | It can be infinite (the default `t_end` in `Simulator.solve`) or the largest float (steady state), and then all changes count as the same time. A short burst of events in a long span also fails |
| `max(abs(t), min(span, k * step))`, with the last solver step | Tried. `k` is a compromise |

With `k = 1000`:

- A loop that starts almost at t = 0 can go undetected with tight tolerances, if the first
  steps are very short. The current code detects these for time scales of 1 s: RK23, BDF and
  LSODA with `rtol=1e-10`, and BDF with `rtol=1e-6`.
- 200 events in 1e-15 s at the start of a span of 1 s still raise `EventLoopError` with RK45
  and DOP853 at `rtol=1e-3`. Those in 1e-13 s work.
- A larger `k` detects more loops and raises more false errors (`k = 1e4` fails for 1e-13 s
  with DOP853). A smaller one does the opposite.

**Root search: what to change**

The tolerance itself is simple: `xtol = 4 * EPS * min(1, max(abs(t_old), abs(t)))`. The
question is where to put it. `scipy_events.solve_ivp` calls scipy's `solve_ivp` once for each
stretch between changes, and the root search is inside that call.

| Option | For | Against |
| --- | --- | --- |
| **Own integration loop in `scipy_events`** (recommended) | Uses scipy's solvers through their public `step()` and `dense_output()`. No hidden replacement | About 100 lines to maintain: `t_eval`, `dense_output`, counts for `terminal=n`, `args`, status and messages |
| Copy scipy's `solve_ivp` and `handle_events` with other globals (tried) | Few lines, and scipy is not modified | Hacky. Could silently stop working if scipy changes its internals |
| Monkeypatch `scipy.integrate` | Few lines | Changes scipy for the whole process |
| Correct the roots after scipy returns | No change to scipy | scipy has already used the wrong root to choose which event stops, and where to cut the output. All of that has to be redone |
| Rescale time before calling scipy | No change to scipy | `max_step`, `first_step`, `dense_output` and `WithSolver` all use the time and need converting |
| Add an option to scipy | The right place in the long term | Does not help with released versions |

**Own loop, in two steps:**

1. Replace the call to scipy's `solve_ivp` with a loop, and check that the results match the
   current ones for all solvers. Fix both tolerances there.
2. Simplify what exists because scipy's loop cannot be changed: `_OdeWrapper` (captures the
   solver), `_MergedEvent` (returns fake signs), `_StartAwareEvent.step_ends` and the second
   root search in `_handle_change_events`.

It would also be the place for sign checks inside each step ("Missed crossings" above).

**Tests to add with the fix,** for time scales from 1e-18 s to 1e9 s and all solvers:
many changes in a short span, a short burst in a long span, the times of `ChangeWhen`
and plain events, and loops that must still raise.

## All piecewise branches are evaluated

The proposal said only the active branch is evaluated. In fact every backend evaluates
all of them.

**Why.** symbolite's code generator (libpythoncode) writes every function as a call,
`real.name(args)`, in the source that `exec` runs with the backend's namespace
(`symbolite/impl/_lang_value_utils.py`). Python evaluates the arguments before the call,
so the right-hand side of `dy/dt = piecewise((log(y), y > 0), 1)` is

```python
dy[0] = real.piecewise(real.log(y[0]), p[0] > 0.5, 1)
```

and `log(y[0])` is computed even when the branch is not used. The if/else inside
libstd's and libnumba's `piecewise` only picks between values already computed. Operators
(`+`, `>`, `**`) are written as Python operators, and constants as `real.pi`. This is the
same for every function, but it only matters for functions that ignore some of their
arguments: `piecewise`, and `boolean.and_` / `or_`, which don't short-circuit like `and` /
`or` (`(x > 0) & (log(x) > 1)` computes `log(x)` for `x <= 0`).

**Effects** (`log(y)` branch at `y = -1`; the result is correct everywhere):

| Backend | Effect |
| --- | --- |
| numpy | `RuntimeWarning: invalid value encountered in log` |
| numba | silent |
| jax | silent value, but NaN **gradients** through the unused branch (the usual `jnp.where` problem); matters once fits or sensitivities differentiate through the RHS |
| libstd | raises `ValueError` (poincare does not simulate with it) |
| sympy, LaTeX | not affected (symbolic) |

The speed cost is one evaluation of each unused branch per call, which only matters for
expensive branches.

**Values are single numbers in some paths and arrays in others** (shapes of the
arguments when poincare calls the generated functions):

| Function | `t` | `y` | So `y[0]` is |
| --- | --- | --- | --- |
| Right-hand side | `()` | `(n_y,)` | a single number |
| Event and mode triggers, changes | `()` | `(n_y,)` | a single number |
| Transform (`with_transform`) | `(n_t,)` | `(n_y, n_t)` | an array over all output times |

The transform assigns one output column at a time (`out[i] = ...`), each over all
output times at once (`solvers._transform_values`). A generated `if` on an array raises
"truth value of an array is ambiguous", so the transform needs `select` / `where`.

**Options:**

- **A flag in the code generator** to write `piecewise` as a nested conditional
  expression, `(a if c else b if d else e)`. poincare would set it for the numpy and
  numba right-hand side, triggers and changes, and keep `select` for transforms and jax.
  This covers the path that runs thousands of times per simulation. With locking on, the
  condition there is only `p[k] > 0.5`. Not tried yet: the change in libpythoncode looks
  small, but the flag has to be passed from poincare per backend and per path.
- **jax:** `lax.cond` evaluates one branch under `jit`, but becomes `select` under `vmap`.
  For gradients, the "double `where`" trick (replace bad inputs before the unsafe
  function) fixes the guards it is applied to.
- **Transform:** call the transform once per output time, so the values are single numbers
  (cheap with numba if the loop runs in compiled code; one Python call per row with
  numpy, but only once per solve), or evaluate each branch only where its condition holds,
  as `np.piecewise` does (needs the branches as functions, not values).
- The transform evaluates the raw condition (`y[0] > 0`), not the mode parameter.
  The rows are computed from saved states after the solve, so this is correct, but a
  row exactly at a switch time uses the raw condition.

## Changing derived and piecewise parameters with `with_values`

Two cases are rejected today, and both could be allowed without recompiling.

| Model | Compiled parameters | `with_values` on | Today |
| --- | --- | --- | --- |
| `p2 = 2 * p1`, no events | `[p2]` | `p1` or `p2` | works |
| `p2 = 2 * p1`, an event changes `p1` | `[p1]` (`p2` substituted as `2 * p1`) | `p1` | works |
| | | `p2` | `ValueError: p2 depends on components that events change` |
| `p2 = where(t > 1, b, a)` | `[_mode_0, a, b]` | `a`, `b` | works |
| | | `p2` | `ValueError: must recompile to change time-dependent assignments` |

**Derived from an event target (`p2 = 2 * p1`).** Keep `p2` as its own entry in `p`, and
have every change that sets `p1` also recompute `p2`. A value set with `with_values`
should then cut `p2` off from `p1`, so the change must stop recomputing it. That needs a
hidden switch parameter, like the `_sel_P` selectors already used for parameters that
events change: `p2 = piecewise((_p2_value, _sel_p2 > 0.5), 2 * p1)`.

`with_events` already does the first part, for added events: `p2` stays in `p`, and is
calculated again after all simultaneous changes (`_added_events._update_derived_first`).
Setting `p2` with `with_values` still raises there, as for declared events.

**Defined as a piecewise or any expression of time or state.** The same selector works
for every dynamic parameter: compile `P` as `piecewise((_P_value, _sel_P > 0.5), expr)`,
and let `with_values({P: 5})` set `_sel_P = 1` and `_P_value = 5`. This would also lift the
existing "must recompile to change time-dependent assignments" rule, but only to
constants: setting `P` to another expression of time or state still needs a new
instance.

**Costs and open points:**

- Two hidden parameters per dynamic parameter, and one more evaluated branch (see "All
  piecewise branches are evaluated"). Only create them for parameters that are used, or
  only on request.
- Whether a value set for a derived parameter should cut it off from what it depends
  on (allow), be ignored after the first event (warn), or raise (today). Undecided.
- Events that change `P` after it was overridden: the override should probably lose,
  as it does for plain parameters.
