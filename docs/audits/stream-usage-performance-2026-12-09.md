# Stream usage metadata performance

The stream decoder checks whether a decoded event supplies usage metadata before reading the value. It still uses the last usage object and ignores missing or non-object values. Event, tool-call and finish handling keep their existing contracts.

On Intel macOS with Kujo 1.10.0, seven alternating runs decoding 2,000 text frames and one terminal usage frame took a median of 191.57 ms before and 169.84 ms after. The decoded results matched, and the offline release gate passed its native, driver and VM fixtures.
