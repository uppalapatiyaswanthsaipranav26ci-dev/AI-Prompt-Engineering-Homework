# Activities 1–5: Prompting Fundamentals

This file records the prompts, representative AI responses, and observations for Activities 1–5 from the supplied worksheet.

## Activity 1 — Basic Prompt Writing (Electricity)

### Prompt A: Vague
> Tell me about electricity.

**Representative AI response**

Electricity is a form of energy associated with electric charges. It is used to power lights, fans, computers, machines, and many other devices. Electricity can be produced in different ways, including power plants that use water, wind, sunlight, coal, or natural gas. It travels through wires and is supplied to homes and industries.

### Prompt B: Clear and specific
> Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students.

**Representative AI response**

1. **Generation:** A power plant converts another form of energy into electrical energy. For example, a hydroelectric plant uses moving water to turn a turbine. The turbine rotates a generator, which produces electricity.
2. **Voltage increase:** A transformer raises the voltage so electricity can travel long distances with lower energy loss.
3. **Transmission:** High-voltage electricity travels through transmission lines from the power station to substations.
4. **Voltage reduction:** Substations use transformers to lower the voltage to safer, useful levels for local distribution.
5. **Distribution:** Distribution lines carry electricity to streets, buildings, and homes. A service connection and meter connect an individual home to the supply.

**Comparison and observation**

The vague prompt gives a correct but general description. It does not specify which part of electricity the learner wants to understand. The specific prompt identifies the process, audience, and level of language, so the answer follows a clear sequence from generation to distribution. Therefore, Prompt B is more useful for the stated learning purpose.

## Activity 2 — Zero-Shot Prompting (Ohm’s Law)

### Zero-shot prompt
> Explain Ohm’s Law.

**Representative AI response**

Ohm’s Law states that the current through a conductor is directly proportional to the voltage across it, provided its temperature and other physical conditions remain constant. Its formula is V = I × R, where V is voltage, I is current, and R is resistance.

**Evaluation**

The AI can define the law and provide its formula even though no example is supplied. However, the explanation may feel abstract to a beginner because the prompt does not request a particular level, application, or example. The answer is correct but brief.

### Improved prompt
> Explain Ohm’s Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation.

**Representative AI response**

Ohm’s Law explains the relationship between voltage, current, and resistance in an electrical circuit. Voltage is the electrical push, current is the flow of electric charge, and resistance opposes that flow.

The formula is **V = I × R**.
- V = voltage, measured in volts (V)
- I = current, measured in amperes (A)
- R = resistance, measured in ohms (Ω)

For example, if a simple bulb circuit has a 12 V supply and the bulb has an effective resistance of 6 Ω, the current is I = V/R = 12/6 = 2 A. Real household bulbs are more complex than a fixed resistor, but the example shows how the quantities are related.

**Observation**

The zero-shot prompt asks for the concept directly and receives a definition. The improved prompt adds simple language, a familiar application, and the formula with symbol meanings. This makes the explanation easier to understand and apply.

## Activity 3 — One-Shot and Few-Shot Prompting

### One-shot prompt
> Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.  
> Now, calculate the resistance if the voltage is 12 V and the current is 3 A.

**Representative AI response**

Using Ohm’s Law, R = V/I.

R = 12/3 = **4 Ω**.

### Few-shot prompt
> Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.  
> Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.  
> Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.  
> Now, calculate the resistance if the voltage is 18 V and the current is 6 A.

**Representative AI response**

Using the same formula as the examples:

R = V/I = 18/6 = **3 Ω**.

**Comparison**

Both prompts produce the correct result. The one-shot prompt provides one demonstration and the AI follows the calculation pattern. The few-shot prompt provides three examples, making the expected format especially clear. In this case the arithmetic is simple, so the answer is correct in both cases; few-shot prompting mainly reinforces the pattern and consistency rather than guaranteeing greater accuracy.

## Activity 4 — Reasoning-Guided Prompting (Series Circuit)

The worksheet asks for visible calculation steps. The response below shows the requested calculation, not private internal reasoning.

### Prompt 1
> Use Ohm’s Law to find current in a series circuit. Output only these 4 bullets:  
> 1. Known values  
> 2. Equivalent resistance Req = R1 + R2 + … (show the sum)  
> 3. Compute I = V/Req (show numbers)  
> 4. Final answer with units (round to 2 decimals).  
> Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω.

**Representative AI response**

1. **Known values:** V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω.
2. **Equivalent resistance:** Req = R1 + R2 + R3 = 3 + 5 + 4 = 12 Ω.
3. **Current:** I = V/Req = 24/12 = 2 A.
4. **Final answer:** **I = 2.00 A**.

### Prompt 2
> Now solve another one using the same 4-bullet format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

**Representative AI response**

1. **Known values:** V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω.
2. **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω.
3. **Current:** I = V/Req = 18/8 = 2.25 A.
4. **Final answer:** **I = 2.25 A**.

**Observation**

The numbered format makes the method easy to follow and check. It separates identifying values, adding series resistances, applying Ohm’s Law, and stating the unit. This reduces the chance of skipping a step or using the wrong resistance total.

## Activity 5 — Prompt Refinement and Role-Based Prompting

### Part A: Prompt refinement (Water Cycle)

**Prompt 1 — Ambiguous**
> Tell me about the water cycle.

**Representative response**

The water cycle is the continuous movement of water between Earth’s surface and the atmosphere. Water evaporates, forms clouds, falls as precipitation, and collects in rivers, lakes, and oceans.

**Observation:** The answer is relevant, but the prompt does not specify length, audience, or format.

**Prompt 2 — Refined**
> Explain the water cycle briefly with its main stages.

**Representative response**

The main stages are evaporation, condensation, precipitation, and collection. The Sun heats water and causes evaporation. Water vapour cools and condenses into clouds. Water falls as rain or other precipitation and collects in water bodies, where the cycle continues.

**Observation:** The prompt asks for a brief explanation and the main stages, so the answer is more focused.

**Prompt 3 — More refined**
> Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.

**Representative response**

- The Sun heats water in rivers, lakes, and oceans.
- The water changes into water vapour and rises. This is called evaporation.
- The vapour cools and forms tiny water drops in clouds. This is condensation.
- Water falls from clouds as rain, snow, or hail. This is precipitation.
- Water collects in rivers, lakes, and oceans, and the cycle starts again.

**Comparison**

Each refinement adds useful instructions. The final prompt specifies audience, length, format, and language level. It gives a clear answer that is easier for an 8th grade student to study.

### Part B: Role-based prompting (Newton’s Laws of Motion)

**Prompt A — Expert engineer**
> You are an expert mechanical engineer. Explain Newton’s Laws of Motion with technical depth and real-world engineering applications.

**Representative response**

Newton’s First Law describes inertia: an object remains at rest or in uniform straight-line motion unless acted on by a net external force. The Second Law relates net force, mass, and acceleration: F = ma. The Third Law states that interacting bodies exert equal and opposite forces on each other. Engineers apply these laws when calculating vehicle acceleration and braking, designing structures and machine parts, and analysing forces in moving systems.

**Prompt B — High school teacher**
> You are a high school physics teacher. Explain Newton’s Laws of Motion simply with everyday life examples for students.

**Representative response**

1. **First Law:** A book stays on a table until someone moves it. Objects do not change their motion unless a net force acts on them.
2. **Second Law:** An empty shopping cart is easier to push than a full one. More force is needed to accelerate a larger mass. The formula is F = ma.
3. **Third Law:** When you jump, your feet push the ground down and the ground pushes you up with an equal and opposite force.

**Prompt C — Beginner**
> Imagine you are a beginner who just learned Newton’s Laws of Motion. Explain them in your own simple words.

**Representative response**

Newton’s laws tell us how things move. First, things usually keep doing what they are doing unless a force changes their motion. Second, a stronger push can cause more acceleration, while heavier objects need more force for the same acceleration. Third, when one object pushes another, the second object pushes back with an equal force in the opposite direction.

**Comparison**

The engineer response uses technical language and applications. The teacher response is organised into three laws and uses familiar examples. The beginner response is conversational and gives a basic overview, but it is less detailed. The high-school-teacher prompt is best for classroom learning because it balances clarity, examples, and correct terminology.
