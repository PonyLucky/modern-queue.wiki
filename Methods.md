# Methods of the ModernQueue class
## \_\_init\_\_(self, max_threads: int = -1)
Create a new ModernQueue object.

Args:
- max_threads (int): The maximum number of threads to use. Defaults to -1 (no limit).

Raises:
- ValueError: If max_threads is 0

Examples:
```python
# Create a queue with a maximum of 4 threads
queue = ModernQueue(max_threads=4)

# Create a queue with no limit
queue = ModernQueue()
```

## add(self, func: Callable, args: dict|tuple)
Add a function to the queue.

Args:
- func (Callable): The function to add.
- args (dict|tuple): The arguments to pass to the function.

Raises:
- TypeError: If func is not callable or args is not a tuple or a dict.

Examples:
```python
# Add a function to the queue
queue.add(func=print_number, args={'number': 1})

# Add a function to the queue, with a tuple of arguments
queue.add(func=print_number, args=(1,))
```

## run(self, is_blocking: bool = True)
Run the queue.

Args:
- is_blocking (bool): Whether to block the function until the queue is finished. Defaults to True.

Raises:
- RuntimeError: If the queue is already running.
- ValueError: If the queue is empty.

Examples:
```python
# Run the queue, blocking the function until finished
queue.run(is_blocking=True)

# Run the queue, in non-blocking mode
queue.run(is_blocking=False)
```

## get_results(self, is_ordered: bool = True)
Get the results of the queue.

If True, the order of the results is the same as the order
of the functions added to the queue.

Args:
- is_ordered (bool): Whether to sort the results. Defaults to True.

Returns:
- (list) The results of the queue.

Examples:
```python
# Get the results of the queue
results = queue.get_results(is_ordered=True)
```

## running(self)
Get the number of threads running.

Returns:
- (int) The number of threads running.

Examples:
```python
# Get the number of threads running
running = queue.running()
```