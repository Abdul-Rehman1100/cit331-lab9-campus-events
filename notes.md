# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array?
It leaves a gap in the numeric keys without renumbering them (e.g. removing index 1 leaves keys 0 and 2).
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
array_filter preserves the original array keys of the matching elements. Wrapping the result in array_values() reindexes it into a fresh 0 based list.
3. What is the PHP equivalent of JavaScript's map, filter and reduce?
array_map(), array_filter(), and array_reduce().
4. What does usort need as its second argument, and what does <=> return?
It needs a comparison callback function taking two elements. The spaceship operator (<=>) returns -1 if the left is less than the right, 0 if equal, and 1 if greater.
5. Why is an array of records the same shape as JSON?
An indexed array of associative arrays maps directly to a JSON array of objects when decoded with json_decode(..., true).

## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
LOCK_EX acquires an exclusive lock on the file during writing, ensuring only one PHP request writes at a time so simultaneous requests do not corrupt the file.
2. What does loadEvents return when the file is damaged? Why not let the error show?
It catches JsonException and returns an empty array ([]). Showing raw errors exposes internal server paths and crashes the page for visitors.
3. Why is the data folder blocked with .htaccess?
To stop visitors from downloading data/events.json directly via their browser, while still allowing PHP to read it from disk.
4. What did the test page print for each row?
Normal: 6, 7, yes, 7, yes, yes, 6. Damaged/Missing file: 0, 1, yes, 1, yes, yes, 0.
5. What would happen to the data if two visitors saved at the same instant without a lock?
Their writes could overlap, resulting in truncated, mixed-up, or corrupted JSON that fails to parse.
