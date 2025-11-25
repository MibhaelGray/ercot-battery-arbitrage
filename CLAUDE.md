# Coding Best Practices for This Project

## Core Philosophy
**Write the simplest code that solves the problem. Nothing more.**

## Golden Rules

### 1. No Premature Optimization
- Don't architect for scale you don't need
- Don't build abstractions for future features that don't exist yet
- If it runs in under 60 seconds, don't optimize it
- Working code beats "enterprise-ready" code

### 2. Simple Data Structures
- Use pandas DataFrames for time series data
- Use plain dictionaries and lists for config
- Don't create custom classes unless absolutely necessary
- Avoid nested data structures if you can flatten them

### 3. Direct Solutions Over Clever Solutions
```python
# Good: obvious what it does
prices_below_zero = df[df['price'] < 0]

# Bad: clever but unclear
prices_below_zero = df.query('price < 0')
```

### 4. Functions Should Be Short
- If a function is >50 lines, it's probably doing too much
- One function = one clear purpose
- Name functions after what they do: `calculate_daily_revenue()` not `process_data()`

### 5. No Premature Abstraction
- Don't build a "BatteryOptimizer" class on day 1
- Start with functions in a single script
- Only refactor when you're actually repeating code 3+ times
- Copy-paste is fine for a portfolio project

### 6. Configuration
- Put magic numbers in variables at the top of your script
- Don't build a config system with YAML files and env vars
- A simple dict or a few constants is fine

```python
# Good
BATTERY_CAPACITY_MWH = 400
BATTERY_POWER_MW = 100
ROUND_TRIP_EFFICIENCY = 0.85

# Overkill for this project
# config.yaml, config parsers, environment management, etc.
```

### 7. Error Handling
- Don't wrap everything in try/except
- Let the code fail obviously if data is missing
- Add error handling only where you've actually seen errors
- It's okay if the script crashes on bad input

### 8. Documentation
- Comments should explain WHY, not WHAT
- Docstrings only for functions you'll forget about
- A good README > extensive inline comments

```python
# Bad
# Loop through each hour
for hour in hours:
    
# Good  
# Skip hours where battery is already at SOC limits
for hour in hours:
```

### 9. Dependencies
- Use standard libraries when possible (pandas, numpy, matplotlib)
- Add new dependencies only if they save you meaningful time
- Don't install something for one function you could write yourself

### 10. File Organization
```
project/
  data/               # Raw data files
  notebooks/          # Exploratory work
  scripts/            # Clean final scripts
  outputs/            # Charts, results
  README.md
```

Don't create elaborate folder structures with src/, tests/, config/, etc.

## What To Avoid

❌ Abstract base classes and inheritance hierarchies  
❌ Design patterns (Factory, Singleton, Observer, etc.)  
❌ Comprehensive test suites (this is analysis, not production code)  
❌ Logging frameworks (print statements are fine)  
❌ ORM libraries or database abstractions  
❌ Async/await for I/O operations  
❌ Type hints everywhere (use them only where they help clarity)  
❌ Building a CLI with argparse for every script  

## When To Refactor

Only refactor when:
1. You're literally copying the same code 3+ times
2. A function is so long you can't understand it
3. You're coming back after a week and can't figure out what the code does

## Remember

This is a portfolio project to demonstrate you can:
- Work with energy market data
- Build optimization models
- Present clear analysis

It is NOT a project to demonstrate you can:
- Build production-grade software architecture
- Handle every edge case
- Scale to millions of users
- Follow enterprise coding standards

**Get it working. Make it clear. Stop there.**