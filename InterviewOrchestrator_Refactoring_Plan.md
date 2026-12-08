# InterviewOrchestrator Refactoring Plan

## Overview
This document outlines the refactoring strategy to extract interview logic from the monolithic `Interview.java` file into a modular `InterviewOrchestrator` pattern using the Strategy design pattern.

## Current State Analysis

### File Structure
- **Interview.java** (990 lines)
  - Contains ~20+ interview mode implementations
  - Large switch statement in `conductInterview()` method
  - Mix of interview strategies and helper methods

- **InterviewMode enum** (20+ modes)
  - Enum with various interview strategies

### Key Methods to Extract
1. `umbrellaSortInterview()` - For umbrella-based sorting modes
2. `binarySearchChunksInterview()` - For binary search chunk modes
3. `traditionalBinarySearchInterview()` - For traditional binary search
4. `nonBinarySearchHCsInterview()` - For non-binary search on chains
5. `binarySearchStringOfExpansionsInterview()` - For longest string expansion
6. `bestMinConfirmedInterview()` - For best minimum confirmed
7. `usingNormalizedDatasetInterview()` - For normalized dataset
8. `getBestSquareCompletion()` - Helper for square completion logic
9. `findLongestStringOfExpansions()` - Helper for expansion chain finding

## Proposed Architecture

### 1. Core Interfaces

#### InterviewStrategy Interface
```java
public interface InterviewStrategy {
    InterviewStats conductInterview(
        InterviewContext context,
        List<Node> nodesToProcess
    );
}
```

#### InterviewContext Interface
```java
public interface InterviewContext {
    BalanceRatio getBalanceRatio();
    Map<Integer, Node> getAllNodesToTheirIDsMap();
    PythonInterpreter getPythonInterpreter();
    // ... other shared dependencies
}
```

### 2. Strategy Implementations

#### Umbrella-Based Strategies
- `UmbrellaSortStrategy` - Base class for umbrella sorting
- `HighestTotalUmbrellaStrategy`
- `SmallestDifferenceUmbrellaStrategy`

#### Binary Search Strategies
- `BinarySearchStrategy` - Base class for binary search
- `BinarySearchChunksStrategy`
- `TraditionalBinarySearchStrategy`
- `BinarySearchStringOfExpansionsStrategy`

#### Non-Binary Search Strategies
- `NonBinarySearchHCsStrategy` - Base class for non-binary search
- `BestMinConfirmedStrategy`
- `UsingNormalizedDatasetStrategy`

#### Balance Ratio Strategies
- `BalanceRatioStrategy` - Base class for balance ratio modes
- `UnityBalanceRatioStrategy`
- `ShannonEntropyBalanceRatioStrategy`
- `QuadraticBalanceRatioStrategy`

### 3. Orchestrator Pattern

#### InterviewOrchestrator Class
```java
public class InterviewOrchestrator {
    private final Map<InterviewMode, InterviewStrategy> strategyMap;
    
    public InterviewOrchestrator() {
        this.strategyMap = buildStrategyMap();
    }
    
    public InterviewStats orchestrate(Interview interview, InterviewMode mode) {
        InterviewStrategy strategy = strategyMap.get(mode);
        if (strategy == null) {
            throw new IllegalArgumentException("Unknown interview mode: " + mode);
        }
        return strategy.conductInterview(interview, mode);
    }
    
    private Map<InterviewMode, InterviewStrategy> buildStrategyMap() {
        // Map each mode to its strategy
    }
}
```

### 4. Helper Classes

#### InterviewHelperFunctions (Existing)
- Keep utility methods here
- `createSubFunction()`
- `getKnownLowUnitsOfEachClassification()`
- `splitChunkIntoPiecesHelper()`

#### InterviewContextImpl (New)
- Concrete implementation of InterviewContext
- Wraps Interview object for strategy access

## Refactoring Steps

### Phase 1: Setup
1. Create `InterviewStrategy` interface
2. Create `InterviewContext` interface
3. Create `InterviewContextImpl` implementation
4. Create `InterviewOrchestrator` class

### Phase 2: Extract Strategies
1. Extract `umbrellaSortInterview()` → `UmbrellaSortStrategy`
2. Extract `binarySearchChunksInterview()` → `BinarySearchChunksStrategy`
3. Extract `traditionalBinarySearchInterview()` → `TraditionalBinarySearchStrategy`
4. Extract `nonBinarySearchHCsInterview()` → `NonBinarySearchHCsStrategy`
5. Extract `binarySearchStringOfExpansionsInterview()` → `BinarySearchStringOfExpansionsStrategy`
6. Extract `bestMinConfirmedInterview()` → `BestMinConfirmedStrategy`
7. Extract `usingNormalizedDatasetInterview()` → `UsingNormalizedDatasetStrategy`

### Phase 3: Extract Helpers
1. Extract `getBestSquareCompletion()` → `SquareCompletionHelper`
2. Extract `findLongestStringOfExpansions()` → `ExpansionChainHelper`

### Phase 4: Refactor Interview.java
1. Remove all extracted methods
2. Add `InterviewOrchestrator` field
3. Update `conductInterview()` to use orchestrator
4. Update `askQuestion()` if needed
5. Ensure all dependencies are properly injected

### Phase 5: Update InterviewMode Mapping
1. Update orchestrator's strategy map
2. Ensure all 20+ modes are mapped correctly
3. Handle special cases (completing square, different comparators)

## File Structure After Refactoring

```
src/main/java/io/github/ryan_glgr/hansel_grapher/functionallogic/Interview/
├── Interview.java (simplified)
├── InterviewMode.java (unchanged)
├── InterviewHelperFunctions.java (unchanged)
├── InterviewOrchestrator.java (new)
├── InterviewStrategy.java (new)
├── InterviewContext.java (new)
├── InterviewContextImpl.java (new)
├── strategies/
│   ├── InterviewStrategy.java
│   ├── UmbrellaSortStrategy.java
│   ├── HighestTotalUmbrellaStrategy.java
│   ├── SmallestDifferenceUmbrellaStrategy.java
│   ├── BinarySearchStrategy.java
│   ├── BinarySearchChunksStrategy.java
│   ├── TraditionalBinarySearchStrategy.java
│   ├── BinarySearchStringOfExpansionsStrategy.java
│   ├── NonBinarySearchHCsStrategy.java
│   ├── BestMinConfirmedStrategy.java
│   ├── UsingNormalizedDatasetStrategy.java
│   └── BalanceRatioStrategy.java
├── helpers/
│   ├── SquareCompletionHelper.java
│   └── ExpansionChainHelper.java
└── context/
    └── InterviewContextImpl.java
```

## Benefits

1. **Separation of Concerns**: Each strategy in its own file
2. **Extensibility**: Easy to add new interview modes
3. **Testability**: Each strategy can be tested independently
4. **Readability**: Interview.java becomes much cleaner (~300 lines instead of 990)
5. **Maintainability**: Changes to specific strategies don't affect others
6. **Consistency**: Clear mapping between modes and strategies

## Potential Challenges

1. **Dependency Injection**: Strategies need access to Interview's fields
   - Solution: Use InterviewContext to pass dependencies

2. **State Management**: Some strategies need to modify shared state
   - Solution: Pass necessary state through context

3. **Performance**: Strategy pattern might add slight overhead
   - Solution: Use pre-built strategy map (O(1) lookup)

4. **Backward Compatibility**: Ensure existing code continues to work
   - Solution: Keep same public API

## Testing Strategy

1. Test each strategy independently with mock contexts
2. Verify orchestrator correctly routes to strategies
3. Ensure all interview modes produce same results as before
4. Test edge cases and error handling
5. Performance testing to ensure no degradation

## Migration Path

1. Keep existing Interview.java for reference
2. Implement new classes in parallel
3. Gradually migrate functionality
4. Test incrementally
5. Final cleanup and removal of old methods

## Estimated Effort

- Phase 1: 2-3 hours
- Phase 2: 4-6 hours
- Phase 3: 2-3 hours
- Phase 4: 2-3 hours
- Phase 5: 1-2 hours
- Testing: 3-4 hours

**Total**: ~15-21 hours
