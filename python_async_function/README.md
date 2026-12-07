# Python - Async
- `0-basic_async_syntax.py`: wait_random coroutine that awaits a random delay and returns it.
- `1-concurrent_coroutines.py`: wait_n spawns wait_random n times concurrently and returns sorted delays using as_completed.
- `2-measure_runtime.py`: measure_time returns the average runtime of wait_n(n, max_delay).
- `3-tasks.py`: task_wait_random returns an asyncio.Task wrapping wait_random.
- `4-tasks.py`: task_wait_n runs task_wait_random n times and returns sorted delays.
