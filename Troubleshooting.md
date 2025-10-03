# Not enough memory

Try either increasing the max allocated memory or [decreasing max queued seeds](Config#max-queued-seeds).

## Changing the maximum allocated memory

### Prism / MultiMC
![A screenshot of the settings tab of a Prism instance](https://raw.githubusercontent.com/wiki/contariaa/seedqueue/prism-memory.png)

Change the "Maximum memory allocation" option.

### Other launchers
Append `-Xmx{size}` to JVM args, where `{size}` is the upper limit, optionally followed by a unit. For example `-Xmx4G` sets the limit at 4 GiB.
Make sure `-Xmx` or `-XX:MaxHeapSize` is only specified once.
