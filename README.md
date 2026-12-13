*This project has been created as part of the 42 curriculum by raulsanc.*

# Philosophers

A solution to the classic **dining philosophers** problem in C, using POSIX threads and mutexes. Each philosopher is a thread that needs two forks (mutexes) to eat; the program must keep everyone alive without data races or deadlocks, and report a death within 10 ms.

## Usage

```sh
make
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals_required]
```

Times are in milliseconds. Examples:

```console
$ ./philo 5 800 200 200 7     # nobody dies, stops after everyone has eaten 7 times
$ ./philo 4 310 200 100       # a philosopher dies
...
311 1 died
```

Each state change is printed as `timestamp_ms philosopher_id action`.

## Design

- **One thread per philosopher** runs the loop *take forks → eat → sleep → think* (`routine.c`).
- **Deadlock prevention:** even philosophers pick up the right fork first and odd ones the left fork first, and even philosophers start 1 ms later. This breaks the circular wait (`forks.c`).
- **Monitor thread** (`boss.c`) checks every philosopher's last meal time and the number of meals, and stops the simulation as soon as someone dies or everyone has eaten enough.
- **Shared data is protected:** a mutex for meal data, one for printing (so lines never mix) and one for the stop flag.
- **Precise sleeping:** `smart_sleep` sleeps in small steps and checks the stop flag, so a death is detected on time.
- **One philosopher:** handled as a special case. With only one fork, he can never eat and dies.

Tested with ThreadSanitizer (`-fsanitize=thread`): no data races reported.

## Files

| File | Purpose |
| --- | --- |
| `main.c`, `parse.c`, `init.c` | Argument validation and setup of threads and mutexes |
| `routine.c`, `forks.c`, `eat.c` | Philosopher life cycle |
| `boss.c`, `stop.c` | Monitor thread and shared stop flag |
| `time.c`, `print.c`, `utils.c` | Timing, thread-safe output, helpers |
| `destroy.c` | Joins threads and frees everything |
