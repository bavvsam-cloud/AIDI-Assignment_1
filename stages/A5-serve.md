# Stage A5: serve
Template stages: Build, Validate, Release, Learn
Goal: a FastAPI endpoint that takes an address and a date and returns a class and probability.
Rule: every feature must be built from the address and date only (look up block/lot in PLUTO 24v2, then read the column).
Done when:
- [ ] The endpoint returns a class and a probability for the example in A3.md
- [ ] A request for a new-build or shared-lot address doesn't crash
- [ ] A short note on drift: what to monitor (see A3.md 3.9)