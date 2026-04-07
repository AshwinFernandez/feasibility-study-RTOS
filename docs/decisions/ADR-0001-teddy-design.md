---
status: accepted 
date: 2026-04-06
decision-makers: Project Team
consulted: Marketing Team
informed: Stakeholders
---


# Architecture and Ship Date for Talking Teddy Bear

## Context and Problem Statement

The team needs to choose between two versions of a talking teddy bear:  
1. Two-chip design  
2. One-chip design using RTOS  

The choice depends on timeline, manufacturing cost, return rates, and total profit. The decision is very sensitive to how long the project takes. If the product ships before November 1, expected sales are 1,000,000 units. If shipped later, sales drop to 300,000 units. Each returned product costs $115, and return rates drop by half for each month of testing.

## Decision Drivers

* Maximize total profit  
* Ship during high demand period around November 1  
* Consider development cost and schedule risk  
* Ensure the project timeline is feasible  

## Considered Options

* Two-chip design with a digital signal bus  
* One-chip design with RTOS and scheduling methods  

## Decision Outcome

**Chosen option: Two-chip design with October shipment**. It lowers risk while still giving high profit.  

The decision is based on an Excel model that calculates profit for each design and ship date, including revenue, manufacturing costs, labor, fixed costs, and returns.  


### Optimistic Scenario (50% Prototype Timeline)

* Two-chip best outcome:  
  * Ship in October  
  * Profit: $64,706,250  

* One-chip best outcome:  
  * Ship in October  
  * Profit: $69,068,750  

In this case, the one-chip design makes slightly more profit.  

### Conservative Scenario (99% Prototype Timeline)

* Two-chip best outcome:  
  * Ship in October  
  * Profit: $39,550,000  

* One-chip best outcome:  
  * Ship in December  
  * Profit: $15,061,250 

In this case, the two-chip design makes much more profit.  

## Pros and Cons of the Options

### Two-chip design

* Good, because it is easier to fix problems and has fewer returns at first  
* Good, because it gives more time before the best ship date  
* Good, because it works reliably in many situations  
* Bad, because it costs more to make each unit  
* Bad, because the maximum profit is a little lower in the best case  

### One-chip design

* Good, because it costs the least to make each unit  
* Good, because it makes the most profit in the best case  
* Bad, because it has very high returns at first  
* Bad, because it is very sensitive to delays  
* Bad, because missing the October ship window lowers profit a lot  


### Final Recommendation

The two-chip design is chosen because it balances profit and risk better than the one-chip design. The one-chip design can make about $4 million more in perfect conditions (only 6% higher than the two-chip design), but it loses over $24 million in worse case scenarios (more than half—compared to the two-chip design). The one-chip design is also very sensitive to delays. Its slowest prototype completion date matches the best ship date, so any delay could miss the November 1st deadline and reduce sales. The two-chip design, in contrast, has more schedule buffer and steady profit.

## Consequences

* Good, because it makes good profit with less schedule risk  
* Good, because it handles development delays better  
* Good, because it keeps the October ship window  
* Bad, because each unit costs more to make  
* Bad, because it doesn’t make the absolute highest profit in perfect conditions  

## Confirmation

This decision is backed by a spreadsheet model that calculates profit for each design at different ship dates. The recommendation is checked by comparing the best profit under both optimistic and conservative assumptions.

The decision should be reviewed again if:
* Development is faster than expected, making the one-chip design less risky  
* Returns improve more than the model predicts  
* Manufacturing costs change a lot  


## More Information

### Model files and outputs
- [Teddy feasibility model](./models/ADR-0001/teddy-feasibility-model.xlsx) (please open this using Microsoft Excel or Apple Numbers)
- [Profit bar graph](./models/ADR-0001/profit-comparison-summary.png)

### Model assumptions (simple)
- Return rates go down by half each month during testing  
- Sales depend on whether shipment occurs before November 1  
- Prototype timing is estimated in two cases:  
  - 50% likely (faster)  
  - 99% likely (slower)  
- Any options before the prototype is ready are not possible and are excluded  

### Model limitations (simple)
- Model doesn't account for exact probabilities for development time (data not available)  
- Model assumes defects drop quickly over time  
- Model doesn’t include manufacturing limits or outside market effects  