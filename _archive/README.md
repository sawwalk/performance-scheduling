# _archive - files kept but not in use

`test_error_messages.py` was found in `src/performance_scheduling/` on 2026-12-19. It is an older copy of `tests/test_error_messages.py`: it imported `performance_scheduling.list_messages`, which does not exist, and sat outside pytest's `testpaths`, so it never ran. Nothing referred to it. Delete it whenever you like.
-- Deleted 19-12-2026
