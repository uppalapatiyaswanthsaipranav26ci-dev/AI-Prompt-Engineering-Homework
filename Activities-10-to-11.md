# Activities 10–11: Prompt Gallery and Real Engineering Challenge

This file records representative tests and observations for Activities 10 and 11. Activity 10 uses clearly labelled sample input so that the templates can be compared fairly. Activity 11 keeps unknown campus measurements as unknown rather than inventing engineering data.

## Activity 10 — Prompt Gallery: Types, Tasks, and Templates

The worksheet asks for four prompt types, each matched to a real-world task, and at least three templates tested. The same sample input is used within each task so the wording can be compared.

### A. Summarization

**Real-world task:** Summarizing a lecture note.

**Sample lecture note (practice input):**

> Electricity is the movement or presence of electric charge. Voltage is the potential difference that drives current through a circuit. Current is the rate of flow of charge, and resistance opposes current. Ohm’s Law is V = IR. In a series circuit, the same current flows through every component and the total resistance is the sum of the individual resistances.

**Template 1**
> Summarize the following lecture note in 5 bullet points.

**Representative output**
- Electricity involves electric charge.
- Voltage is the potential difference that drives current.
- Current is the rate of flow of charge.
- Resistance opposes current; Ohm’s Law is V = IR.
- In a series circuit, current is the same through each component and resistances add.

**Template 2**
> Write a 100-word summary highlighting only key concepts.

**Representative output**

Electricity involves electric charge and its behaviour in a circuit. Voltage is the potential difference that drives current, while current is the rate at which charge flows. Resistance opposes the flow of current. Ohm’s Law connects these quantities through the formula V = IR. In a series circuit, the same current passes through every component. The total resistance of series components is found by adding their individual resistances. These basic ideas help explain and calculate the behaviour of simple electrical circuits.

**Template 3**
> Summarize this text as if explaining to a 10th-grade student.

**Representative output**

Electricity is related to electric charges. Voltage is like the push that makes charge move, current is the flow of charge, and resistance makes that flow harder. Ohm’s Law connects them using V = IR. When resistors are connected in series, the same current flows through all of them, and their resistances are added.

**Comparison**

Template 1 is best for quick revision because it gives five clear points. Template 2 is useful when a paragraph is required, but the requested word count may be approximate. Template 3 is best when the reader needs simpler language. The most effective template depends on the purpose; for quick lecture revision, Template 1 is the best fit.

### B. Information Extraction

**Real-world task:** Extracting names and roles from a project report.

**Sample project-report input (fictional practice data):**

> The Smart Irrigation project was completed by Asha, who served as Team Leader; Ravi, who designed the circuit; and Meena, who prepared the project documentation.

**Template 1**
> List only the names of students from this project report.

**Representative output**

Asha, Ravi, Meena.

**Template 2**
> Extract names and match them with their roles (e.g., Team Leader, Designer). Present in a table.

**Representative output**

| Name | Role |
|---|---|
| Asha | Team Leader |
| Ravi | Circuit Designer |
| Meena | Documentation |

**Template 3**
> Identify key contributors from this report and categorize by responsibility.

**Representative output**

- **Leadership:** Asha — Team Leader
- **Circuit design:** Ravi — designed the circuit
- **Documentation:** Meena — prepared the project documentation

**Comparison**

Template 2 is the most effective for this task because it clearly pairs every name with a role in a table. Template 1 is suitable only when names are needed. Template 3 gives useful categories but is less compact. The fictional names are sample data, not details from a real student report.

### C. Paraphrasing

**Real-world task:** Rewriting a paragraph in simple words for a presentation.

**Sample paragraph (practice input):**

> Renewable energy sources such as solar and wind power are increasingly used because they can reduce dependence on fossil fuels and lower greenhouse gas emissions during operation.

**Template 1**
> Paraphrase the following paragraph in simpler language.

**Representative output**

Solar and wind energy are being used more often because they reduce the need for fossil fuels and produce fewer greenhouse gas emissions while operating.

**Template 2**
> Rewrite this text in formal academic style.

**Representative output**

Renewable energy technologies, including solar and wind power, are gaining wider adoption because they can reduce reliance on fossil fuels and limit greenhouse gas emissions during operation.

**Template 3**
> Rephrase this paragraph for a 2-minute class presentation.

**Representative output**

Today, solar and wind power are becoming more common. They help us depend less on fossil fuels and can reduce greenhouse gas emissions while producing electricity. This makes them important options for a cleaner energy future.

**Comparison**

Template 1 is best for simple everyday language. Template 2 is appropriate for a formal report. Template 3 is most suitable for speaking in class because it sounds natural when read aloud and is audience-friendly.

### D. Question Answering

**Real-world task:** Preparing for an exam with quick answers.

**Sample question (practice input):**

> What is the function of a resistor in an electric circuit?

**Template 1**
> Answer this question in one line.

**Representative output**

A resistor limits or controls the flow of electric current in a circuit.

**Template 2**
> Give a detailed answer with an example.

**Representative output**

A resistor is an electrical component that provides resistance and helps control the current in a circuit. It can protect sensitive components from excessive current. For example, a resistor connected in series with an LED limits the current flowing through the LED and helps prevent damage.

**Template 3**
> Answer as if you are a teacher explaining to students.

**Representative output**

A resistor is a component that opposes the flow of electric current. Think of it as a way to control how much current passes through a circuit. For example, when we connect an LED to a power supply, we use a suitable resistor in series to limit the current and protect the LED.

**Comparison**

Template 1 is useful for last-minute revision but may be too short for a descriptive exam. Template 2 gives detail and a practical example. Template 3 is the best overall for learning because it explains the idea in a teacher-like way and connects it to a familiar circuit.

### Overall reflection for Activity 10

Small changes in wording can change the format, level of detail, tone, and audience suitability of an answer. Instructions such as “5 bullet points,” “in a table,” “formal academic style,” or “for a 2-minute presentation” make the output more useful for a particular task. A prompt should state the purpose and required format, and important extracted facts should still be checked against the original source.

## Activity 11 — Real Engineering Challenge: Optimizing Solar Panel Placement on Campus Rooftops

### Challenge

Optimizing solar panel placement on campus rooftops to maximize energy output and minimize cost.

### Prompt v1 — Initial broad prompt

> Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost.

**Representative AI response**

A campus can improve solar energy production by identifying rooftops with good sunlight exposure, reducing shade, selecting efficient panels, and arranging panels to use roof space effectively. The campus should compare installation costs, maintenance needs, and expected electricity generation. A professional site survey should be completed before selecting a final layout.

**What is missing?**

The prompt does not provide the number or type of buildings, roof dimensions, shading information, budget, structural limits, electricity use, or local regulations. The answer is a useful starting point but is too general to make a design decision.

### Prompt v2 — Refined with context and steps

> Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.  
> Task: Provide a step-by-step plan to optimize solar placement. Include:  
> 1. Assumptions (insolation source, panel W/m², setbacks)  
> 2. Usable roof area per building (state method)  
> 3. Estimated capacity (kWp) and annual yield (kWh)  
> 4. 2 layout options with brief pros/cons  
> 5. High-level cost and payback estimate  
> 6. Key risks & mitigations.

**Representative AI response — planning framework**

1. **Collect site information:** Measure each roof and record its type, orientation, slope, obstructions, shading, access routes, and condition. Obtain structural drawings where available.
2. **Estimate usable area:** Start with measured roof area, then subtract setbacks, shaded zones, access paths, equipment areas, and reserved spaces. Do not assume the full roof is available for panels.
3. **Assess solar resource:** Use a recognised solar-resource dataset and a site-specific shading assessment. State the dataset, period, tilt, orientation, and performance assumptions used.
4. **Estimate capacity:** Once usable area is known, estimate panel count using the selected module dimensions and layout. Convert the total module rating into kWp.
5. **Estimate annual generation:** Use an appropriate yield model that accounts for local solar resource, orientation, shading, temperature, inverter losses, and other system losses.
6. **Compare layouts:** One layout can prioritise maximum generation; another can prioritise easier access, lower installation complexity, and lower cost.
7. **Estimate cost and payback:** Obtain current quotations and use the campus electricity tariff, self-consumption, export compensation, and operating costs. Payback cannot be calculated reliably without these inputs.
8. **Manage risks:** Have a qualified professional assess roof loading, waterproofing, wind loads, electrical protection, fire access, and grid interconnection requirements.

**Two layout concepts**

- **Option A — Maximum energy:** Use suitable unshaded roof zones and arrange modules to maximise annual generation, while maintaining required clearances. It may require more complex mounting and careful shading analysis.
- **Option B — Lower complexity and cost:** Prioritise large, accessible roof areas with simpler mounting and wiring routes. It may generate less total energy but can be easier to install and maintain.

**What improved?**

The second prompt specifies four buildings, roof types, location, budget, grid connection, and required deliverables. It asks for measurable outputs and a step-by-step method. However, actual roof areas, structural capacity, shading, tariffs, and site survey results are still missing, so numerical capacity, yield, and payback figures should not be invented.

### Prompt v3 — Refined with constraints and deliverables

> Using the same campus, add these constraints: roof load limit = [kg/m²], obstacle and tree shading present (heights up to [m]), reserved roof areas = [m²], target payback ≤ 4 years, maintenance access corridors = [m].  
> Deliverables (required):  
> - Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback  
> - 3 scenarios: (A) max energy, (B) least cost, (C) balanced — each with pros/cons  
> - Regulatory checklist (electrical/code/net-metering)  
> - Bill of materials (top-level) and O&M plan (bullets)  
> - Gantt-style timeline (milestones)  
> - Acceptance criteria (what success looks like)  
> Format the response with headings and bullet points.

**Representative AI response — structured project proposal**

#### 1. Inputs required before numerical design

The bracketed values are placeholders and must be filled using measured or verified information. The following data are also needed:

- Measured roof dimensions and drawings for all four buildings.
- Structural engineer’s allowable additional load for each roof.
- Roof condition, waterproofing details, and wind-load design requirements.
- Shading survey showing nearby trees, buildings, tanks, and other obstacles.
- Reserved areas and required maintenance corridors.
- Campus electricity bills, load profile, sanctioned load, and applicable export tariff.
- Current vendor quotations and approved equipment specifications.

#### 2. Per-building planning table

| Building | Roof type | Usable area | Capacity | Annual yield | Cost | Payback |
|---|---|---:|---:|---:|---:|---:|
| Building 1 | Flat RCC | To be surveyed | Not yet calculable | Not yet calculable | Quote required | Not yet calculable |
| Building 2 | Flat RCC | To be surveyed | Not yet calculable | Not yet calculable | Quote required | Not yet calculable |
| Building 3 | Sloped metal | To be surveyed | Not yet calculable | Not yet calculable | Quote required | Not yet calculable |
| Building 4 | Sloped metal | To be surveyed | Not yet calculable | Not yet calculable | Quote required | Not yet calculable |

Usable area should be calculated from measured roof geometry after excluding setbacks, shading zones, reserved spaces, equipment, and access corridors. Capacity and yield should only be calculated after the layout and site-specific solar assumptions are verified.

#### 3. Three scenarios

- **A — Maximum energy:** Prioritise the best solar resource and largest suitable unshaded area. Pros: potentially higher generation. Cons: may involve more complex layouts, mounting, and maintenance planning.
- **B — Least cost:** Prioritise simple roof zones, shorter cable routes, standard mounting, and fewer installation complications. Pros: simpler construction and potentially lower upfront cost. Cons: may leave some generation potential unused.
- **C — Balanced:** Select roof zones that provide a practical balance between energy generation, cost, structural suitability, and access. Pros: balanced operation and maintenance. Cons: requires careful comparison of multiple design options.

#### 4. High-level regulatory and safety checklist

- Confirm current local distribution-company requirements for grid connection and net metering.
- Check applicable electrical safety rules, protection, earthing, isolation, and labelling.
- Verify inverter and module certifications required by the relevant authorities and utility.
- Obtain structural approval for roof loading, wind uplift, and mounting arrangements.
- Maintain safe access, fire-safety provisions, and maintenance clearances.
- Obtain all required campus, utility, and local approvals before installation.

The project team must confirm current requirements with the relevant utility and qualified professionals; this checklist is not a substitute for statutory approval.

#### 5. Top-level bill of materials

- Solar PV modules.
- Grid-connected inverters.
- Roof-specific mounting structures and fasteners.
- DC and AC cables, connectors, conduits, and cable trays.
- DC/AC isolators, protection devices, surge protection, and distribution equipment.
- Earthing and lightning-protection components as required by the approved design.
- Generation monitoring and metering equipment.
- Safety signage and access provisions.

#### 6. Operation and maintenance plan

- Monitor daily generation and compare it with expected performance.
- Inspect modules, mounting hardware, cables, and visible connections periodically.
- Clean modules according to site conditions and manufacturer guidance.
- Check inverter alarms, protection devices, and earthing as part of planned maintenance.
- Keep maintenance records and arrange qualified personnel for electrical work.

#### 7. Illustrative Gantt-style milestones

| Phase | Main activity | Sequence |
|---|---|---|
| 1 | Roof, shade, and structural survey | Week 1–2 |
| 2 | Energy assessment and preliminary layouts | Week 3–4 |
| 3 | Utility checks, approvals, and quotations | Week 5–7 |
| 4 | Final design and procurement | Week 8–10 |
| 5 | Installation and electrical work | After approvals and delivery |
| 6 | Testing, commissioning, and handover | After installation |

This is a planning sequence only. Actual duration depends on surveys, approvals, procurement, and site conditions.

#### 8. Acceptance criteria

- Structural and electrical designs are reviewed and approved by qualified professionals.
- Utility and campus approvals are obtained before grid connection.
- Installed capacity matches the approved design and equipment schedule.
- Protection, earthing, isolation, metering, and monitoring tests pass.
- Access corridors and maintenance clearances are preserved.
- Generation is monitored and compared with a documented expected-yield estimate.
- Project cost and payback are assessed using verified quotations and actual tariff data.

**Important limitation:** The worksheet's budget of ₹25,00,000 and target payback of four years are planning constraints, not proof that the project can meet them. No roof dimensions, structural load limits, measured shading data, or electricity tariff details were supplied. A real engineering proposal must fill those gaps before stating capacity, annual energy, cost, or payback.

### Quick debrief

- **After v1:** The broad prompt did not give enough information for a measurable design. Roof dimensions, shading, structure, budget, and safety requirements were missing.
- **After v2:** The campus context, building types, location, budget, grid connection, and requested calculations made the task more specific. The method became clearer, but site measurements and financial inputs were still unavailable.
- **After v3:** The prompt added structural, shading, reserved-area, access, payback, and reporting constraints. It also required comparable scenarios, a materials list, timeline, and acceptance criteria. The best scenario cannot be selected until real survey and cost data are available.

## Overall conclusion

Across these activities, clear prompts produced more focused and useful answers. Specifying the task, audience, context, format, constraints, and expected output helped improve relevance and completeness. AI responses should still be checked, especially for calculations, technical safety, and real engineering decisions.
