# Debugging Process

## Corresponding function@call to Actions
Passing the flag `-dre="compute_actions\|do_match"` to `sleek` prints out all searched actions. So, it is not easy to determine which path of searched actions leads to entailment validity or invalidity. The following process helps you determine it. For an example, see https://github.com/zhengqunkoo/hipsleek/issues/1#issuecomment-660422890.
1. Starting from the first `compute_actions` function@call, for each `compute_actions` and `do_match` function@call, determine the search path taken to reach that function@call (you might need to compare the entailments between function@calls to determine this). Append to the search path the action taken at that function@call.
1. The entrypoint to the search path must be the first `compute_actions` function@call.
1. The exitpoint to the search path is the function@call with the same search path as the search path in the residue.

## Fine Debugging
The debug output can contain some amount of aliased ghost variables, as hipsleek linearizes consumption of variables. Also, variable names can contain numbers that vary from run to run. This makes debugging by comparing between two outputs mentally taxing. The following process eases comparing two outputs. For an example, see https://github.com/zhengqunkoo/hipsleek/issues/1#issuecomment-660977388.
1. Write the output of `hip` or `sleek` to two files, one before the change, and one after the change.
1. Assuming these two files have mostly similar actions, then these files must differ mostly only on variable names, but the way these variables are used is still the same. Replace the variable names in one file with the variable names from the other file.