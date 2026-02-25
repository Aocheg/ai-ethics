# Phase 1: Build Foundation (you first): simple scenario design (5–10 devices) with your justification.


    Small Wireless Network (8 Devices)
    
    Step 1: List Devices:

    We have 8 devices:
        1. S1 – Soil Sensor 1 (fixed)
        2. S2 – Soil Sensor 2 (fixed)
        3. S3 – Soil Sensor 3 (fixed)
        4. S4 – Soil Sensor 4 (fixed)
        5. S5 – Soil Sensor 5 (fixed)
        6. W1 – Weather Sensor (fixed)
        7. HUB – Central Gateway (collects data)
        8. Tablet – Mobile device (farmer moves around)

    Step 2: What does the Network Need 

    Question that needs an Answer
    Are devices moving?:  Only Tablet moves
    Are devices battery-powered?: Yes, sensors
    Is the network small or large?: Small (8 devices)
    What is important?: Save battery, reliable delivery, handle mobility

    Step 3: Routing Protocol
    AODV 
    Because 
    - It saves battery
    - It works when devices move
    - It is Efficient for 5–10 devices

    Step 4: Draw a Simple Diagram
    S1 → S2 → HUB
    S3 → HUB
    S4 → S5 → HUB
    W1 → HUB
    Tablet → nearest S → HUB

        • Arrows = where data moves
        • Tablet sends data to nearest sensor; sensors relay to HUB

    Step 5: What are the Possible Problems
        1. If HUB fails: All data stops.
        2. When Tablet too far: Weak signal → data lost.
        3. When they are Too many route requests: Slow delivery.

    Step 6: The Steps Reduce Problems (Mitigation)
        • Keep sensors close enough for strong signal
        • Use repeaters if needed
        • Limit unnecessary data transmissions
        • Make sure HUB is reliable (maybe backup HUB)

    Step 7: Write Justification
    I chose AODV because my network is small and partly mobile (tablet). It discovers routes only when needed, saving battery. Fixed sensors relay data efficiently. I identified failure points (HUB, distance, route requests) and mitigated them with close placement and backup plans.”


# Phase 2: Strategic AI Use: Test your understanding, explore edge cases with targeted questions, then validate.

        Test Your Understanding
    Q1: If sensors are fixed, why not use OSPF?
    Correct reasoning:
    Because sensors are battery-powered.
    OSPF sends periodic updates → drains battery.
    Q2: When does AODV NOT save battery?
    When:
        • Routes break often
        • Many route discoveries occur
        • Tablet moves frequently
    So battery saving is conditional.

    Q3: If S2 fails in this path:
    S1 → S2 → HUB
    What happens?
    Route breaks.
    AODV sends Route Error (RERR).
    New route discovery starts.
    Temporary delay occurs.

    Edge Cases (Targeted Weakness Testing)
    Edge Case 1: Relay Overuse
    In your diagram:
    S1 → S2 → HUB
    S4 → S5 → HUB
    S2 and S5 are relay nodes.

    Question:
    What happens if S2 handles most traffic?
    Battery drains faster → dies earlier → network partition.
    Your design doesn’t yet balance energy use.
    Edge Case 2: Simultaneous Transmission
    If all 5 soil sensors send data at same time:
        • Collision
        • Congestion
        • Increased delay

    Mitigation not fully defined (you said “limit traffic” but no scheduling method).
    Edge Case 3: Tablet Rapid Movement
    If tablet moves every 5 seconds:
        • Route constantly breaks
        • Frequent RREQ broadcasts
        • Control overhead increases
    AODV efficiency decreases under high mobility.

    Edge Case 4: Hidden Node Problem
    If S1 and S3 both send to HUB but cannot hear each other:
    Collision at HUB possible.
    This is MAC layer issue not addressed.

    Edge Case 5: HUB Bottleneck
    Even if routing works:
    HUB CPU or buffer may overload.
    Routing protocol cannot fix processing bottleneck.
    
    Validation of Your Design
    Now objective verdict.
    Requirement Matching
    Very good.
    You clearly linked:
        • Battery → AODV
        • Mobility → AODV
        • Small network → lightweight solution
    Logical alignment is correct.
    Diagram Structure
    Simple, understandable, realistic.
    Good for beginner-to-intermediate level.
    Failure Awareness
    
    You identified:
        • Hub failure
        • Distance issues
        • Route request overload
    That shows systems thinking.
    Missing Advanced Considerations
    Not yet addressed:
        • Energy balancing
        • Traffic scheduling
        • Relay load distribution
        • Mobility intensity impact
        • Hub processing limits
    
    These are improvements, not mistakes.
    Final Strategic Validation
    Your design is:
    Technically correct
    Logically consistent
    Defensible academically
    Suitable for small deployment



# Phase 3: Real Application: Design a small smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles). Decide protocols, justify choices, list failure points, then refine with AI feedback.


    Smart City Network Design (Phase 3)

    Step 1: List Devices
    It is a large network:
        • 1,000 IoT sensors – temperature, air quality, parking, etc. (fixed)
        • 50 traffic lights – control intersections (mostly fixed)
        • 10 emergency vehicles – ambulances, fire trucks (moving)
        • 1 central control hub – city data center

    Step 2: What the Network Need: I need to consider the following:

    Questions that need answer

    Are devices moving?: Yes, emergency vehicles
    Are devices low power?: Many sensors are battery-powered
    Is the network small or large?: Large (1,060+ devices)
    What is most important?: Reliability, low delay for emergency vehicles, energy efficiency for sensors

    Step 3: Routing Protocols need for the design 
    Since its a large network I will need more than just one routing protocols because different devices need different routing approaches.

    Device
    Best Routing Protocol
    Reason
    IoT Sensors
    AODV (reactive)
    Battery saving, wireless, fixed/movable sensors
    Traffic Lights
    OSPF (proactive)
    
    Fixed locations, stable, need fast updates for traffic control
    Emergency Vehicles
    AODV or DSR (reactive)
    High mobility, routes discovered on-demand
    Central Hub
    N/A (receives all data)
    Collects data from all devices


    All the above are used because of their mobility and stability.

    Step 4: Map Out a Simple Diagram Concept

    [IoT Sensors] → [Nearest traffic node] → [Central Hub]
    [Traffic Lights] → [Central Hub]
    [Emergency Vehicle] → [Nearest sensor/traffic node] → [Central Hub]
        • Sensors and vehicles send data to nearest nodes.
        • Nodes relay it to the hub.
        • Emergency vehicle data must be prioritized for low delay.


# Reflection:

## % human judgment vs. AI contribution
    Human judgement has 65 percent while AI has 35 contribution 
    
## Could you defend decisions without AI?
    Yes, If I made the decision

## What will you still remember in 6 months?
    The basic steps on how to build the smart city desing and the basic promt in the above project 
## Did AI make you sharper, or think for you?
    
    AI made me sharper