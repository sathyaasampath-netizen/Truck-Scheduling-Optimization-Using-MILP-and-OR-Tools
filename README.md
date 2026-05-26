# Project Overview

This project focuses on solving a truck scheduling optimization problem using **Mixed Integer Linear Programming (MILP)** and **Google OR-Tools**. The objective is to assign trucks to delivery routes efficiently while minimizing transportation costs and satisfying operational constraints.

The model incorporates realistic logistics requirements such as:

- Truck availability
- Route coverage requirements
- Daily working hour limitations
- Fuel and driver costs
- Overtime cost considerations
- Workload balancing

The project also includes sensitivity analysis to evaluate the robustness of the model under different operational conditions.

---

# Objectives

The primary objectives of this project are:

1. Formulate the truck scheduling problem mathematically using MILP
2. Implement the optimization model using Google OR-Tools
3. Extend the model with real-world operational constraints
4. Perform sensitivity analysis to test model robustness

---

# Background

Transportation scheduling is one of the most computationally challenging problems in logistics and supply chain management.

The truck scheduling problem involves assigning limited transportation resources (trucks) across multiple delivery routes while satisfying operational requirements and minimizing cost.

The project is based on classical logistics optimization concepts including:

- Truck Dispatching Problem
- Vehicle Routing Problems (VRP)
- Mixed Integer Programming (MIP)
- Transportation Optimization Models

---

# Mathematical Model

## Sets

- **T** = Set of trucks
- **R** = Set of routes
- **D** = Set of days

---

## Decision Variable

Binary assignment variable:

x(t,r)

Where:

- x(t,r) = 1 → Truck t assigned to route r
- x(t,r) = 0 → Otherwise

---

## Objective Function

Minimize total transportation cost:

**Minimize:**

Z = ΣΣ(Fuel Cost + Driver Cost) × Route Duration × Assignment

---

## Constraints

### Route Coverage Constraint

Every route must receive the required number of trucks.

### Daily Working Hour Constraint

Total truck working hours cannot exceed daily limits.

### Truck Availability Constraint

Trucks can only be assigned on available days.

### Binary Constraint

Assignment variables must be binary:

x(t,r) ∈ {0,1}

---

# Cost Structure

## Transportation Cost

The route assignment cost is calculated using:

**Assignment Cost =**

(Fuel Cost + Driver Cost) × Route Duration

---

## Extended Cost Function

Total cost includes:

- Regular transportation cost
- Overtime cost

Total Cost:

Regular Cost + Overtime Cost

---

# Dataset Description

Synthetic logistics data was generated for testing purposes.

## Route Data

Includes:

- Route ID
- Day
- Start Time
- End Time
- Duration
- Required Trucks

---

## Truck Data

Includes:

- Truck ID
- Availability Schedule
- Maximum Working Hours
- Fuel Cost
- Driver Cost

---

## Cost Data

Includes:

- Base transportation cost
- Overtime cost

---

# Implementation Using Google OR-Tools

The optimization model was implemented using:

- Python
- Google OR-Tools
- SCIP Solver

Key implementation components include:

### Decision Variable Creation

Truck-to-route assignment variables:

```python
x[t, r] = solver.IntVar(0,1,f"x_{t}_{r}")
```

### Route Coverage Constraints

```python
solver.Add(
sum(x[t,r] for t in trucks)
>= required_trucks[r]
)
```

### Truck Availability Constraints

```python
if availability[t][route_day[r]] == 0:
    solver.Add(x[t,r]==0)
```

### Working Hour Constraints

```python
solver.Add(
sum(duration[r]*x[t,r]
for r in routes)
<= max_hours[t]
)
```

### Objective Function

```python
solver.Minimize(
sum(
(fuel_cost[t]+driver_cost[t])
*duration[r]*x[t,r]
)
)
```

---

# Base Model Results

The optimization model successfully generated an optimal truck schedule.

### Total Transportation Cost

**2625**

### Key Findings

- All routes were serviced successfully
- Working-hour constraints were satisfied
- Truck availability constraints were respected
- Cost-efficient trucks were prioritized

---

# Extended Model

Additional real-world factors were added:

## Overtime Cost

Added penalties when truck working hours exceed standard limits.

Benefits:

- More realistic scheduling
- Reduced excessive utilization

---

## Workload Balancing

Additional fairness constraints were introduced to distribute workload evenly across trucks.

Benefits:

- Reduced driver fatigue
- Better maintenance planning
- Improved sustainability

---

# Extended Model Results

### Total Cost

**2027.5**

### Improvements

- Better resource allocation
- Balanced workload distribution
- Improved operational sustainability

---

# Sensitivity Analysis

Sensitivity analysis was performed by changing daily working-hour limits.

| Hour Multiplier | Total Cost |
|-----------------|------------|
| 0.8 | 2645 |
| 1.0 | 2625 |
| 1.2 | 2625 |

---

# Key Findings

### Reduced Capacity

Reducing truck working hours:

- Increases cost
- Requires more trucks
- Reduces flexibility

### Increased Capacity

Increasing capacity beyond required levels:

- Does not significantly improve performance
- Creates unnecessary resource utilization

---

# Managerial Insights

The model provides practical business insights:

### Cost Efficiency

- Lower-cost trucks receive more assignments
- Fuel and labor costs strongly influence scheduling

### Capacity Planning

- Additional resources do not always improve performance
- Proper resource utilization is more important

### Workload Distribution

- Balancing workload improves long-term sustainability
- Prevents excessive use of individual trucks

### Constraint Impact

Operational constraints significantly affect:

- Scheduling flexibility
- Total cost
- Resource allocation

---

# Tools and Technologies Used

- Python
- Google OR-Tools
- SCIP Solver
- Mixed Integer Linear Programming (MILP)
- Optimization Techniques
- Sensitivity Analysis

---


# Limitations

Current model limitations include:

- Uses synthetic data
- Assumes deterministic conditions
- Does not include multi-depot logistics
- Does not consider traffic delays
- Does not include unexpected disruptions

---

# Future Improvements

Potential future enhancements:

- Include stochastic demand
- Real-time scheduling implementation
- Multi-depot logistics optimization
- Traffic-aware routing
- Dynamic scheduling under uncertainty

---

# Conclusion

This project demonstrates how Mixed Integer Linear Programming (MILP) can effectively solve complex truck scheduling problems. The optimization model successfully minimized operational cost while satisfying practical logistics constraints.

The addition of overtime and workload balancing constraints improved realism and provided stronger managerial insights.

The project highlights how optimization models can support efficient, sustainable, and data-driven decision-making in transportation and logistics systems.

---

**Master of Data Analytics**  
**University of Niagara Falls**  
**Operational Analytics**
