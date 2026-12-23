<!--
author: Joban Singh
language: en
narrator: US English Female
-->

# Nugget 3: AI-Based Data Analysis and Anomaly Detection

Micro-credential: AI-Assisted Predictive Maintenance in Industrial Machines

Author: Joban Singh

Target group: Second-year mechatronics apprentices

Estimated learning time: 45 minutes

## Learning Objective

By the end of this nugget, learners will be able to interpret machine sensor data, identify unusual patterns and evaluate AI-generated maintenance warnings.

## 1. Workplace Scenario

--{{0}}--

Imagine that you are a mechatronics apprentice working in a manufacturing company.

An electric motor drives a conveyor belt. Sensors continuously measure its temperature and vibration.

During the week, both temperature and vibration gradually increase.

An AI-based monitoring system generates a warning about unusual machine behaviour.

Your supervisor asks you to examine the sensor data and recommend a suitable next step.

*Think about it:* Does an AI warning automatically mean that a machine is defective?

## 2. What Is Artificial Intelligence?

Artificial intelligence (AI) refers to computer systems that perform tasks such as recognising patterns, analysing information and supporting decisions.

In predictive maintenance, AI can help technicians:

- Analyse large amounts of sensor data.
- Recognise unusual machine behaviour.
- Identify possible developing faults.
- Support maintenance planning.
- Reduce unexpected machine downtime.

AI does not guarantee that every machine failure will be detected.

## 3. How AI Supports Predictive Maintenance

The following process illustrates how AI can support maintenance decisions.

text
Machine
   |
   v
Industrial Sensors
   |
   v
Data Collection
   |
   v
AI-Based Data Analysis
   |
   v
Warning or Recommendation
   |
   v
Human Verification
   |
   v
Maintenance Decision


The AI system analyses available data, while qualified technicians remain responsible for evaluating the results and taking safe action.

## 4. What Is an Anomaly?

An anomaly is a measurement or pattern that differs significantly from expected behaviour.

Examples in industrial machines include:

- Unusually high motor temperature.
- Increasing bearing vibration.
- Unexpected changes in electrical current.
- Abnormal pressure fluctuations.

An anomaly may indicate a developing fault, a change in operating conditions or a sensor problem.

An anomaly is not automatically proof of machine failure.

## 5. Normal and Abnormal Machine Behaviour

| Parameter | Normal example | Unusual example |
|-----------|----------------|-----------------|
| Temperature | Stable temperature | Increasing temperature |
| Vibration | Stable vibration | Increasing vibration |
| Current | Stable current | Unexpected current increase |
| Pressure | Stable pressure | Unusual fluctuations |

Normal operating conditions depend on the machine, its workload, environmental conditions and manufacturer specifications.

## 6. Practical Example: Motor Sensor Data

The following fictional measurements were collected from an electric motor operating under comparable conditions.

| Day | Temperature (°C) | Vibration (mm/s) |
|-----|------------------|------------------|
| Monday | 42 | 2.0 |
| Tuesday | 44 | 2.2 |
| Wednesday | 48 | 2.8 |
| Thursday | 54 | 3.6 |
| Friday | 60 | 4.8 |

*Observe the data:*

Both temperature and vibration increase throughout the week.

This pattern may indicate a developing mechanical or operational problem that requires investigation.

The measurements are illustrative and must not be interpreted as universal machine safety limits.

## 7. Visualising the Data

The following text-based graph illustrates the increasing vibration measurements.

text
Vibration (mm/s)

Monday       ****          2.0
Tuesday      ****          2.2
Wednesday    ******        2.8
Thursday     *******       3.6
Friday       **********    4.8


The graph shows a clear upward trend.

AI-based systems can help recognise such patterns automatically.

## 8. How Does AI Detect Unusual Patterns?

An AI-based monitoring system may learn patterns from historical machine data.

New sensor measurements can then be compared with expected patterns.

When the measurements differ significantly from expected behaviour, the system may generate a warning.

However, the reliability of the warning depends on:

- Data quality.
- Suitable training data.
- Sensor accuracy.
- Machine operating conditions.
- The limitations of the AI model.

## 9. Understanding AI Warnings

Imagine that the monitoring system generates the following message:

*AI Warning: Unusual increase in motor temperature and vibration. Inspection recommended.*

Possible explanations include:

- Bearing wear.
- Insufficient lubrication.
- Mechanical misalignment.
- Increased machine workload.
- Incorrect sensor measurements.

The warning provides information for investigation, but it does not confirm the exact cause.

## 10. Human Responsibility and Workplace Safety

When an AI warning appears, a mechatronics apprentice should:

1. Review the available sensor measurements.
2. Inform the responsible supervisor or technician.
3. Check relevant operating information.
4. Follow approved workplace safety procedures.
5. Support further investigation under qualified supervision.

Never touch moving machine components or perform unauthorised repairs.

AI supports human decisions but does not replace professional responsibility.

## 11. Practical Learning Activity

Review the sensor data from Monday to Friday.

Answer the following questions:

- Which two measurements are increasing?
- On which day is vibration highest?
- What possible problems could explain the trend?
- What should an apprentice do after receiving an AI warning?

Discuss your answers with a partner or instructor.

Suggested duration: 10 minutes.

## 12. Knowledge Check

Complete the following interactive questions to check your understanding.

### Question 1

What is an anomaly in machine sensor data?

- [( )] A measurement that always confirms machine failure.
- [(X)] A measurement or pattern that differs from expected behaviour.
- [( )] A scheduled maintenance activity.

[[?]] An anomaly represents unusual behaviour but does not automatically confirm a fault.

### Question 2

The vibration increases from 2.0 mm/s on Monday to 4.8 mm/s on Friday. What is the increase?

- [( )] 1.8 mm/s
- [(X)] 2.8 mm/s
- [( )] 3.8 mm/s
- [( )] 4.8 mm/s

[[?]] Subtract the initial measurement from the final measurement.

### Question 3

An AI system detects unusual motor vibration. What is the most appropriate response?

- [( )] Ignore the warning completely.
- [( )] Immediately replace the motor without investigation.
- [(X)] Inform the responsible technician and investigate the warning safely.

[[?]] AI warnings require human evaluation and appropriate safety procedures.

### Question 4

Which statements about AI-based anomaly detection are correct? Select all correct answers.

- [[X]] AI can help identify unusual patterns in sensor data.
- [[ ]] Every AI warning confirms a machine fault.
- [[X]] Data quality influences the reliability of AI predictions.
- [[ ]] AI completely replaces maintenance technicians.
- [[X]] Qualified humans must evaluate AI warnings.

[[?]] AI supports maintenance decisions, but human supervision remains essential.

## 13. Summary

- AI can analyse machine sensor data and recognise unusual patterns.
- Anomalies may indicate developing machine problems.
- Increasing temperature and vibration can support early fault investigation.
- AI warnings do not automatically confirm machine failure.
- Reliable data, human verification and workplace safety are essential.

## 14. References

- U.S. Department of Energy (2010). Operations and Maintenance Best Practices: A Guide to Achieving Operational Efficiency, Release 3.0.

- National Institute of Standards and Technology (2023). [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1).

  - LiaScript (n.d.). [LiaScript Documentation](https://liascript.github.io/).

## 15. Licence and AI Declaration

Author: Joban Singh

Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

Image credits: No external images are used. The text-based diagrams and graphs were created for this learning nugget.

AI declaration: ChatGPT (OpenAI) was used to support the development of learning content, workplace examples, quiz questions and LiaScript code. The author is responsible for reviewing technical accuracy, educational suitability and final content.

Data declaration: All workplace scenarios and sensor measurements are fictional and are provided for educational purposes only.

End of Nugget 3
