# SPRAM-Memory-and-Encryption-module-ASIC-in-SCL-180-nm

# Memory and Encryption ASIC in SCL 180 nm

![Technology: SCL 180 nm](https://img.shields.io/badge/Technology-SCL%20180%20nm-24558A) ![Design flow: RTL to GDSII](https://img.shields.io/badge/Design%20flow-RTL%20to%20GDSII-5B4193) ![Status: Submitted for fabrication](https://img.shields.io/badge/Status-Submitted%20for%20fabrication-23704F)

This ASIC integrates a SPRAM memory block and a small part of encryption hardware modules in the **SCL 180 nm CMOS process**. The project spans memory layout, encryption RTL, macro abstraction, and chip-level physical implementation.

**Tapeout milestone** · The RTL-to-GDSII flow is complete. The final GDSII was submitted to the **ChipIN team at C-DAC Bengaluru** for fabrication.

[Design flow](#design-flow) · [Macro LEF generation](#macro-lef-generation) · [Physical implementation](#physical-implementation) · [Fabrication handoff](#fabrication-handoff)

## Design flow

The memory layout and encryption RTL enter the flow through different paths. They meet at chip-level integration, where the logical connectivity must agree with the physical pins available to the router.

```mermaid
flowchart TD
    A["Memory block layout"] --> B["Cadence Abstract Generator"]
    B --> C["Macro LEF"]
    D["Encryption RTL"] --> E["Logic synthesis"]
    E --> F["Gate-level netlist"]
    F["Gate-level netlist"] --> G["Physical Design Flow"]
    G["Physical Design Flow"] --> H["Layout"]
    H["Layout"] --> B["Cadence Abstract Generator"]
    C --> I["Chip-level integration"]
    I --> J["Floorplan and power distribution"]
    J --> K["Placement, clock tree and routing"]
    K --> L["Post-route checks and stream-out"]
    M["Detailed macro and standard-cell layouts"] --> L
    L --> N["Final GDSII"]
    N --> O["Submission to ChipIN at C-DAC Bengaluru"]
```

## Macro LEF generation

**Cadence Abstract Generator was used to generate the LEF files for the macros.** Each LEF describes the macro footprint, the metal shapes available for pin connections, and the regions that must remain clear of top-level routing. M2 Layer is used for defining the texts and the drawing used for the macros output and input signals to reach to the P&R boundary.

USED: P&R Boundary

| Step | What it establishes |
| --- | --- |
| 1. Read the layout | Load the macro layout with its process layer definitions. |
| 2. Define the boundary | Establish the footprint and origin used for macro placement. |
| 3. Identify the pins | Associate signal, power, and ground terminals with accessible metal shapes. |
| 4. Extract and Abstract routing obstructions | Identify occupied regions on each routing layer. |
| 5. Export and review the LEF | Check dimensions, pin names, bus indices, pin layers, and obstructions against the source layout and logical interface. |

The **macro LEF** guides placement and routing. The **macro GDSII** supplies the detailed internal geometry when the final chip layout is assembled. Both views must agree on the macro origin, orientation, and pin locations.

## Macro LEF Generation with Cadence Abstract Generator

Cadence Abstract Generator was used to generate LEF abstracts for five macros in the SCL 180 nm design. Each abstract describes the macro boundary, pin locations, and routing obstructions used during chip-level placement and routing.

<!-- Replace the numbered labels with the actual macro names before publishing. -->

| Macro 1 | Macro 2 |
|:---:|:---:|
| ![Macro 1 layout abstract](https://github.com/user-attachments/assets/076049ae-7876-451b-96a0-4b7d9cc2ac69) |  ![Macro 1 layout abstract](https://github.com/user-attachments/assets/6c2f497d-b438-4a33-a461-594e1b134f0d) |

| Macro 3 | Macro 4 |
|:---:|:---:|
| ![Macro 3 layout abstract](https://github.com/user-attachments/assets/0b74340c-31c2-4814-baf7-cd7595975bd7)| ![Macro 4 layout abstract](https://github.com/user-attachments/assets/e363b691-eb65-4013-871e-8fde7966c24b)|

**Macro 5**

 ![Macro 5 layout abstract](https://github.com/user-attachments/assets/9a283ae7-8d1d-450a-a234-90f7133de250)

## Physical implementation

| Stage | Implementation detail |
| --- | --- |
| **01 · RTL and interfaces** | Describe the encryption logic in RTL and define its top-level connections. Keep port names, directions, and bus ordering consistent across logical and physical views. |
| **02 · Logic synthesis** | Apply timing constraints and map the digital logic to SCL 180 nm standard cells. The resulting gate-level netlist defines connectivity for physical implementation. |
| **03 · Design import** | Load the netlist, timing constraints, technology LEF, cell and macro LEFs, and timing libraries. Resolve each macro instance to its physical master. |
| **04 · Floorplanning** | Define the die and core boundaries, orient the macros, and assign top-level pins. Reserve routing space near macro pins and supply connections. |
| **05 · Power planning** | Build the power and ground distribution network and connect it to the macro supply pins and standard-cell rows. |
| **06 · Placement and clock tree synthesis** | Place the standard cells around the macros. Build the clock tree and review congestion, clock skew, and timing. |
| **07 · Signal routing** | Route the top-level connections to macro and standard-cell pins using the process routing rules and LEF obstructions. |
| **08 · Post-route review** | Review connectivity, extract routing parasitics, and analyze timing. Physical verification covers design-rule checking (DRC) and layout-versus-schematic (LVS) comparison. |
| **09 · GDSII stream-out** | Assemble the routed top level with the detailed macro and standard-cell layouts. Apply the process layer map and review the exported hierarchy. |

## Fabrication handoff

| Item | Project record |
| --- | --- |
| **Process** | SCL 180 nm CMOS |
| **Submitted deliverable** | Final chip-level GDSII |
| **Recipient** | ChipIN team, C-DAC Bengaluru |
| **Status** | DRC & LVS Clean |

**Final GDSII**

 ![Design](https://github.com/user-attachments/assets/57758f09-a7c9-41b1-80c2-d10ed3659409)

> **Confidentiality**  
> This page documents the public implementation flow. The memory organization, encryption architecture, RTL, netlists, detailed layouts, verification reports, and fabrication database are confidential.


## Learning and Hands-on Practice

Interested in learning how to generate macro LEF files with **Cadence Abstract Generator** or how the other Cadence tools fit into the **RTL-to-GDSII flow**? Feel free to reach out. I’m available by email to discuss hands-on exercises in macro abstraction, synthesis, place and route, and physical verification.

**Email:** [nita.debajyotiece@gmail.com](mailto:nita.debajyotiece@gmail.com)
