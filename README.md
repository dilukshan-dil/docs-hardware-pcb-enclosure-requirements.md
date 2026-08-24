# docs-hardware-pcb-enclosure-requirements.md
# PCB & 3D Enclosure Requirements and Review Workflow

## 1. Purpose

This document defines the requirements and review workflow that must be completed before starting PCB layout or 3D enclosure modelling.

No PCB layout, fabrication output, or enclosure modelling shall begin until the required inputs are available, reviewed, and approved.

## 2. Primary Owner

**Dilukshan**

## 3. Dependencies

* Product requirements from **Ahesh**
* Electrical assumptions and technical requirements from **Damsith**

---

# 4. PCB Requirements

## 4.1 PCB Design Tools

The following PCB design tools are known or may be available for the project:

* Autodesk Eagle
* KiCad

The selected tool shall be confirmed before PCB design starts.

## 4.2 PCB Editable Source Files

The following editable files should be available where applicable:

* Schematic source files
* PCB layout source files
* Component library files
* Footprint/library files
* BOM source
* PCB design project files

Editable source files must be retained so that the design can be modified in the future.

## 4.3 PCB Export and Review Files

The following outputs may be required:

* Schematic PDF
* PCB layout PDF
* Gerber files
* Drill files
* BOM
* PCB 3D render
* PCB drawing
* STEP model where applicable

---

## 4.4 PCB Input Checklist

### Electrical Requirements

* [ ] Schematic is available.
* [ ] Schematic has been reviewed.
* [ ] Input voltage is defined.
* [ ] Output voltage is defined.
* [ ] Normal operating current is defined.
* [ ] Maximum current is defined.
* [ ] Power requirements are defined.
* [ ] Protection requirements are defined.

### Components

* [ ] Complete component list is available.
* [ ] Component values are confirmed.
* [ ] Component ratings are confirmed.
* [ ] Component footprints are confirmed.
* [ ] Special/high-temperature components are identified.
* [ ] BOM is available.

### Connectors and Interfaces

* [ ] Input connectors are defined.
* [ ] Output connectors are defined.
* [ ] Connector types are confirmed.
* [ ] Connector locations are defined.
* [ ] Communication interfaces are defined.
* [ ] Cable requirements are defined.

### Mechanical Requirements

* [ ] PCB length is defined.
* [ ] PCB width is defined.
* [ ] PCB thickness is defined.
* [ ] Mounting holes are defined.
* [ ] Mounting-hole locations are confirmed.
* [ ] Keep-out areas are identified.
* [ ] Required PCB-to-enclosure clearances are defined.

### Thermal Requirements

* [ ] Heat-producing components are identified.
* [ ] Maximum operating temperature is defined.
* [ ] Thermal limits are defined.
* [ ] Heat-sink requirements are identified.
* [ ] Ventilation requirements are identified.

### Manufacturing Requirements

* [ ] Required PCB quantity is confirmed.
* [ ] PCB layer count is defined.
* [ ] Board thickness is confirmed.
* [ ] Minimum track width is defined where required.
* [ ] Minimum clearance is defined where required.
* [ ] Minimum drill size is defined where required.
* [ ] Manufacturer limitations are confirmed.
* [ ] PCB material is confirmed.

---

# 5. 3D Enclosure Requirements

## 5.1 3D Modelling Tools

The following 3D modelling tools are known or may be available:

* SolidWorks

The selected modelling tool shall be confirmed before enclosure modelling starts.

## 5.2 Enclosure Editable Source Files

The following editable CAD files should be available where applicable:

* Part files
* Assembly files
* CAD source files
* 2D engineering drawings

## 5.3 Enclosure Export and Review Files

The following outputs may be required:

* STEP
* PDF mechanical drawings
* 3D renders
* Assembly views

STEP should be used when CAD model exchange is required. STL may be used for 3D printing.

---

## 5.4 Enclosure Input Checklist

### PCB Information

* [ ] Final PCB dimensions are available.
* [ ] PCB thickness is confirmed.
* [ ] PCB mounting holes are confirmed.
* [ ] Mounting-hole positions are available.
* [ ] PCB component height is considered.
* [ ] PCB connector locations are confirmed.

### Openings and Interfaces

* [ ] Power connector opening is defined.
* [ ] Communication connector openings are defined.
* [ ] Switch openings are defined.
* [ ] Button openings are defined.
* [ ] LED openings are defined.
* [ ] Display openings are defined.
* [ ] Cable entry points are defined.

### Ventilation and Thermal

* [ ] Ventilation requirements are defined.
* [ ] Heat-producing components are identified.
* [ ] Airflow requirements are considered.
* [ ] Maximum enclosure operating temperature is defined.

### Size and Mechanical Requirements

* [ ] Maximum enclosure length is defined.
* [ ] Maximum enclosure width is defined.
* [ ] Maximum enclosure height is defined.
* [ ] PCB clearance is defined.
* [ ] Internal component clearance is defined.
* [ ] External clearance requirements are defined.

### Material and Manufacturing

* [ ] Enclosure material is selected.
* [ ] Manufacturing method is selected.
* [ ] 3D printing requirements are defined if applicable.
* [ ] CNC requirements are defined if applicable.
* [ ] Sheet-metal requirements are defined if applicable.
* [ ] Manufacturing limitations are confirmed.

### Assembly

* [ ] Enclosure assembly method is defined.
* [ ] Screw/fastener requirements are defined.
* [ ] PCB mounting method is defined.
* [ ] Serviceability requirements are considered.
* [ ] Required mechanical tolerances are defined.

### Environment

* [ ] Indoor/outdoor operation is confirmed.
* [ ] Dust exposure is considered.
* [ ] Moisture exposure is considered.
* [ ] Temperature range is defined.
* [ ] Required protection level is identified where applicable.

---

# 6. Review Workflow

## Stage 1 – Product Requirements Review

Product requirements shall be collected and reviewed before technical design starts.

**Responsible:** Ahesh + Dilukshan

**Required output:**

* Approved product requirements
* Initial PCB requirements
* Initial enclosure requirements
* List of unanswered questions

---

## Stage 2 – Electrical/Schematic Review

The schematic and electrical assumptions shall be reviewed before PCB layout.

The review shall confirm:

* Components
* Component values
* Voltage levels
* Current requirements
* Connectors
* Interfaces
* Protection circuits
* Electrical assumptions

**Reviewer:** Damsith

**Approval:** Required before PCB layout starts.

---

## Stage 3 – PCB Layout Review

The PCB layout shall be reviewed after placement and routing.

The review shall check:

* Component placement
* Routing
* PCB dimensions
* Mounting holes
* Connector positions
* Clearances
* Thermal requirements
* Manufacturing limitations

**Reviewer:** Damsith

**Approval:** Required before fabrication files are released.

---

## Stage 4 – Fabrication Output Review

The final manufacturing files shall be checked before PCB production.

Required review items:

* Gerber files
* Drill files
* BOM
* PCB drawing
* Final PCB dimensions
* Design revision

No fabrication output shall be released without approval.

---

## Stage 5 – Enclosure Review

The 3D enclosure model shall be reviewed after the PCB mechanical information has been approved.

The review shall check:

* PCB fit
* PCB mounting
* Connector access
* Openings
* Ventilation
* External dimensions
* Internal clearances
* Material
* Manufacturing method
* Assembly method
* Tolerances

---

## Stage 6 – Final Mechanical Fit Review

The final PCB and enclosure shall be reviewed together.

The following shall be confirmed:

* [ ] PCB fits correctly inside the enclosure.
* [ ] Mounting holes are aligned.
* [ ] Connectors are accessible.
* [ ] Components have sufficient clearance.
* [ ] Enclosure openings are correctly positioned.
* [ ] No mechanical interference exists.
* [ ] Ventilation is sufficient.
* [ ] Assembly can be completed correctly.

Final approval is required before manufacturing.

---

# 7. Questions for Ahesh

The following product requirements must be answered before design work starts:

* [ ] What is the main function of the PCB?
* [ ] What are the required inputs and outputs?
* [ ] What connectors are required?
* [ ] What communication interfaces are required?
* [ ] What are the maximum PCB dimensions?
* [ ] How many PCBs are required?
* [ ] Are there any PCB size limitations?
* [ ] Are there any enclosure size limitations?
* [ ] Are switches, buttons, LEDs, or displays required?
* [ ] What type of enclosure is expected?
* [ ] What manufacturing method is preferred?
* [ ] What operating environment is expected?

---

# 8. Questions for Damsith

The following electrical and technical requirements must be answered:

* [ ] What is the input voltage?
* [ ] What are the required output voltages?
* [ ] What is the normal operating current?
* [ ] What is the maximum current?
* [ ] Is the schematic finalized?
* [ ] Is the component list finalized?
* [ ] Are all footprints confirmed?
* [ ] What PCB layer count is required?
* [ ] Are there high-temperature components?
* [ ] Are heat sinks required?
* [ ] Are there any thermal limitations?
* [ ] What protection circuits are required?
* [ ] What communication interfaces are required?
* [ ] Are there any special PCB manufacturing requirements?
* [ ] Are clearance or creepage requirements applicable?

---

# 9. Approval Conditions

PCB layout shall not start until:

* [ ] Product requirements are available.
* [ ] Electrical requirements are available.
* [ ] Schematic is reviewed.
* [ ] Components and footprints are confirmed.
* [ ] PCB dimensions are confirmed.
* [ ] Connector and interface requirements are confirmed.

3D enclosure modelling shall not start until:

* [ ] PCB dimensions are approved.
* [ ] PCB mounting positions are approved.
* [ ] Connector positions are confirmed.
* [ ] Component height/clearance requirements are available.
* [ ] Enclosure size limits are confirmed.
* [ ] Material and manufacturing method are confirmed.

---

# 10. Evidence of Completion

The following evidence shall be provided:

* [ ] Completed PCB requirements checklist
* [ ] Completed enclosure requirements checklist
* [ ] Schematic review evidence
* [ ] PCB review evidence
* [ ] Fabrication output review evidence
* [ ] Enclosure review evidence
* [ ] Final mechanical fit review evidence
* [ ] List of unanswered technical questions
* [ ] Final approved revision
* [ ] Pull Request link

---

# 11. Pull Request

The completed document shall be saved as:

`docs/hardware/pcb-enclosure-requirements.md`

The changes shall be submitted through a GitHub Pull Request.

The Pull Request shall include:

* Completed requirements checklist
* Technical review evidence
* List of unanswered questions
* Final document changes

The Pull Request shall close the related Issue after review and approval.

---

# 12. Scope

This task is limited to the PCB and 3D enclosure requirements and review workflow.

It does not include:

* Software development
* Machine learning development
* PCB manufacturing
* Final PCB production
* Final enclosure production

The purpose of this document is to ensure that all required information is available and approved **before PCB layout or 3D enclosure modelling begins**.

---

# 13. Final Workflow

**Product Requirements**

↓

**Electrical Requirements**

↓

**Schematic Review – Damsith**

↓

**PCB Layout**

↓

**PCB Review – Damsith**

↓

**Gerber/Fabrication Output Review**

↓

**PCB Mechanical Information Approved**

↓

**3D Enclosure Modelling**

↓

**Enclosure Review**

↓

**PCB + Enclosure Final Fit Review**

↓

**Final Approval**

↓

**Manufacturing**
