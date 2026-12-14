# Uzima Borehole Drilling Management System — Database Design & Architecture

## 1. System Overview & Problem Statement
Uzima Borehole Drilling System is a relational database application designed to automate operational workflows, cost estimation, and record management for a Kenyan borehole drilling and water infrastructure company serving industrial, commercial, and domestic clients.

The system replaces manual paper-based tracking with a normalized relational database that stores client registrations, drilling contracts, equipment installations, plumbing specifications, and maintenance records for accurate billing and fast historical retrieval.

## 2. Core Business Logic & Automated Pricing Rules
The database models multi-variable pricing and service workflows across four operational modules:
- **Borehole Drilling Services:** Categorizes projects by client type (*Industrial, Commercial, Domestic*) and drilling method (*Symmetric, Core, Geo-technical*), incorporating down-payment and survey fee rules.
- **Water Pump Installation:** Calculates pump installation charges dynamically based on **pump type** (*Submersible Electric, Solar, Hand Pump*), **borehole depth (meters)**, and **tank elevation height above ground**.
- **Water Tank Installation:** Computes tank installation costs scaled by **tank capacity (in liters)**.
- **Plumbing & Pump Maintenance:** Tracks plumbing installations priced by **pipe material/type**, **pipe diameter (inches)**, **pipe length**, and **number of water outlets**, alongside ongoing pump maintenance logs.

## 3. Normalized Relational Database Schema (3NF)

| Table Name | Primary Key | Foreign Keys | Key Attributes |
| :--- | :--- | :--- | :--- |
| **`Clients`** | `ClientID` | — | `FullName`, `ClientCategory` (Industrial/Commercial/Domestic), `Phone`, `Location`, `RegistrationDate` |
| **`DrillingProjects`** | `ProjectID` | `ClientID` | `DrillingType` (Symmetric/Core/Geo-technical), `BoreholeDepthMeters`, `SurveyFee`, `DrillingFee`, `StartDate`, `Status` |
| **`PumpInstallations`** | `PumpInstallID` | `ProjectID` | `PumpType` (Submersible/Solar/Hand), `DepthMeters`, `TankHeightMeters`, `BasePumpCost`, `DepthAndHeightSurcharge`, `TotalPumpCost` |
| **`TankInstallations`** | `TankInstallID` | `ProjectID` | `CapacityLiters`, `TankCost`, `InstallationDate` |
| **`PlumbingAndMaintenance`** | `ServiceID` | `ProjectID` | `ServiceCategory` (Plumbing/Maintenance), `PipeType`, `PipeDiameterInches`, `PipeLengthMeters`, `OutletCount`, `ServiceCharge` |
| **`Payments`** | `PaymentID` | `ClientID`, `ProjectID` | `PaymentDate`, `AmountPaid`, `TaxAmount`, `BalanceDue`, `PaymentMethod` |

## 4. Software Engineering & Data Integrity Artifacts
- **Entity-Relationship Modeling:** Implemented one-to-many (`1:N`) relationships linking each client to multiple drilling projects, equipment installations, and billing records with referential integrity enforced.
- **Data Validation & Input Controls:** Applied lookup lists for standardized service categories, range checks on physical dimensions (depth, pipe diameter, tank capacity), and required-field constraints to eliminate data entry anomalies.
- **Automated Queries & Reporting:** Built parameterized queries and summary reports to compute itemized client invoices, total project revenues by service category, and tax breakdowns.
