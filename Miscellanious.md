These functions are primarily software only functions that do not interact with the hardware in any way.

## Functions
### `int32_t map(int32_t x, int32_t in_min, int32_t in_max, int32_t out_min, int32_t out_max);`
Maps an integer from an input range to an integer in an output range.
**Parameters:**
* `x` -- Integer value to be mapped.
* `in_min` -- Minimum value of the input range.
* `in_max` -- Maximum value of the input range.
* `out_min` -- Minimum value of the output range.
* `out_max` -- Maximum value of the output range.

**Returns:** An integer between `out_min` and `out_max`.