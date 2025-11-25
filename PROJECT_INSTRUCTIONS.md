# ERCOT Battery Storage Arbitrage Optimizer

## Project Goal
Build a model that optimizes battery storage charging/discharging decisions in the ERCOT market to maximize revenue from energy arbitrage and ancillary services.

## Core Objectives

1. **Data Collection**
   - Pull historical day-ahead (DA) and real-time (RT) prices from ERCOT
   - Get ancillary services pricing data (Reg Up, Reg Down, ECRS)
   - Focus on 2023-2024 data (12-24 months)
   - Use Houston hub or North load zone

2. **Battery Model**
   - Model a 100MW / 400MWh battery (4-hour duration)
   - Account for 85% round-trip efficiency
   - Include basic degradation costs (~$0.01/kWh cycled)
   - Track state of charge constraints (0-100%)

3. **Optimization Strategy**
   - Simple DA/RT price spread arbitrage
   - Identify charge windows (low/negative prices)
   - Identify discharge windows (high prices)
   - Optional: incorporate ancillary services revenue

4. **Backtesting & Analysis**
   - Compare optimized strategy vs. naive baseline (charge at night, discharge during day)
   - Calculate total revenue, cycles per year, ROI metrics
   - Highlight key profitable events (winter storm, summer peaks, negative pricing)
   - Show monthly/quarterly performance breakdown

5. **Deliverables**
   - Clean Python notebooks or scripts
   - Revenue analysis with clear charts
   - Brief writeup (1-2 pages) explaining methodology and findings
   - GitHub repo with clear README

## Success Criteria
- Model demonstrates clear outperformance vs. naive strategy
- Code is clean, well-commented, and reproducible
- Analysis clearly shows when and why the optimization works
- Results are presented in a way that's useful for an energy trader/operator

## Timeline
Complete in 2-3 weeks, spending ~10-15 hours total

## Key Technical Decisions
- Use pandas for data manipulation
- Use simple optimization (linear programming or heuristic rules)
- Don't build a real-time trading system - this is historical backtest only
- Focus on making the analysis clear over making the model complex