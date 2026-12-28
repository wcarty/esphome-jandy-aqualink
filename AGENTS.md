# Agent Instructions — `esphome-jandy-aqualink`

## Required Before Committing & Pushing
1. **Always update unit tests alongside code changes:**
   - Any change to `components/jandy_aqualink/jandy_proto.{h,cpp}` **must** be accompanied by matching updates in `tests/cpp/test_jandy_proto.cpp` (especially bitmask assertions in `test_keypad_status_and_heaters()`).
   - Any change to `jandy/*.py` or `components/jandy_aqualink/__init__.py` **must** be checked against `tests/test_*.py`.
2. **Verify CI stays green:** After pushing, confirm GitHub Actions (`C++ unit tests` and Python `unittest`) pass.
