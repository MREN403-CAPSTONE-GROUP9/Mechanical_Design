# Mechanical Design

**MREN 403 | Autonomous Snow-Clearing Robot for Kingston City Sidewalks**

This repository contains the mechanical design files and supporting engineering documentation for our autonomous snow-clearing robot. It serves as the central location for SolidWorks models, engineering drawings, design calculations, and preliminary concepts.

## Design Requirements
- Snowplow should be wider than the wheel width when at maximum angle
- Maximum angle is 25 degrees based on [Kage Innovation](https://kageinnovation.com/what-does-it-mean-to-angle-plow/)
- Snowplow should meet the road at a 65 degree angle [SIMA](https://resources.sima.org/snow-and-ice-resource-center/cutting-edge)
- Should be at least height of tires?????

## Design History
- Rev 0: Designed a generic plow that would use 2 linear actuators to accomplish the yaw and raise functions. This was assuming that a Husky A200 would be provided
- Rev 1: Designed a base model for the plow to attach to the Lynxmotion A4WD1 chassis. Utilizing a 4-bar lifting system to raise a plate that will later have the plow mounted. After this design was printed, it was found that the tolerance left for printing was not enough. 
- Rev 2: Enlarged the tolerances from Rev 1. Along with adding the second servo and the initial design of the plow. The plow is 385mm wide to account for the robot width when on an angle.


## Repository Structure

| Folder | Description |
|---|---|
| `CAD/` | SolidWorks parts, assemblies, and engineering drawings. |
| `Design_Calculations/` | Supporting engineering calculations, component sizing, and mechanical analysis. |
| `Concepts/` | Preliminary sketches, design concepts, and reference material. |
| `Images/` | CAD renderings, diagrams, and project visuals. |

## Getting Started

- **CAD Models:** Navigate to `CAD/` to access mechanical components and assemblies.
- **Design Calculations:** Navigate to `Design_Calculations/` for supporting engineering analysis.
- **Concept Development:** Navigate to `Concepts` to view preliminary designs and sketches.

SolidWorks files should be opened with their associated part and assembly references to ensure proper functionality.

## Related Repositories
- [Main Project Portfolio](https://github.com/MREN403-CAPSTONE-GROUP9)
- [Project Management Board](https://github.com/orgs/MREN403-CAPSTONE-GROUP9/projects/1)

---

**MREN 403 Capstone | Queen's University | 2026–2027**
