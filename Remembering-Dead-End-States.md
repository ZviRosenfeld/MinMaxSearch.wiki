Say we've found that all paths from state x lead to Player.Max wining. It makes sense to remember this state so that next time we encounter it we won't need to re-calculate the paths from x to Max's win.

This is what SearchEngine's RememberDeadEndStates is for.

RememberDeadEndStates can receive 3 values:
```CSharp
    public enum RememberStatesMode
    {
        /// <summary>
        /// Never remember states
        /// </summary>
        Never,

        /// <summary>
        /// Remember states we've encountered in the current search, but don't remember states between searches.
        /// </summary>
        InSameSearch,

        /// <summary>
        /// If a state is encountered in one search, we'll remember it for the next searches performed by the same SearchEngine.
        /// </summary>
        BetweenSearches,
    }
```

In my bench-marking tests, RememberDeadEndStates managed to search time to up to a third of the original time.

*Please note that RememberDeadEndStates will only work if the state overrides object's Equals and GetHashCode methods in a meaningful way.*

## Removing Old States

Remembering old states can take up a lot of memory. To solve this, SearchEngine exposes 2 methods that remove old states.
```CSharp
/// <summary>
/// Clears the remembered DeadEndStates.
/// </summary>
public void Clear() 
{
    ...
}

/// <summary>
/// Clears the remembered DeadEndStates that meat the shouldClear Func criteria. 
/// This method can be used in the background while waiting for the user's next move.
/// </summary>
/// <param name="shouldClear"> If this Func returns true, the state will be cleared</param>
/// <param name="cancellationToken"></param>
public void SmartClear(Func<IState, bool> shouldClear, CancellationToken cancellationToken)
{
    ...
}
```

Let's look at an example of how we can use SmartClear. Say we've created a game of chess. Let's say that at some point player Min looses his queen. That means we can now call SmartClear to clear all states that have a white queen on them.
```CSharp
...
searchEngine.SmartClear(s => s.ContainsQueen(), someCancellationToken);
...
```

It's probably a good idea to call SmartClean in the background while you're waiting for the user's next move.