<!--
author: Joban Singh
version: 0.1.0
language: en
narrator: UK English Female
mode: Textbook
-->

# Nugget 1: Introduction to Predictive Maintenance

*Micro-credential:* AI-Assisted Predictive Maintenance in Industrial Machines

*Author:* Joban Singh

*Target group:* Second-year mechatronics apprentices

*Estimated learning time:* 45 minutes

## Learning Objective

By the end of this nugget, learners will be able to distinguish between reactive, preventive and predictive maintenance and select a suitable maintenance strategy for a workplace scenario.

## 1. Workplace Scenario

--{{0}}--
Imagine that you are a mechatronics apprentice working in a manufacturing company.

An electric motor drives a conveyor belt in your factory. One day, the motor stops working unexpectedly. Production stops, and the maintenance team must repair the motor.

Your supervisor wants to prevent similar breakdowns in the future.

The company plans to use sensors and artificial intelligence to monitor the motor and identify possible problems before it fails.

*Think about it:* Would it be better to repair the motor after it fails or identify the problem before a breakdown occurs?

## 2. What Is Maintenance?

Maintenance includes activities that keep machines in good working condition or restore them after a failure.

There are three common maintenance strategies.

| Strategy | When is maintenance performed? | Example |
|----------|--------------------------------|---------|
| Reactive | After a failure | Repairing a broken motor |
| Preventive | At planned intervals | Replacing a bearing every six months |
| Predictive | Based on machine condition | Inspecting a bearing after an abnormal vibration warning |

--{{0}}--
Reactive maintenance responds to failures. Preventive maintenance follows a planned schedule. Predictive maintenance uses machine condition data to support maintenance decisions.

## 3. How Does Predictive Maintenance Work?

Predictive maintenance uses machine condition data to identify possible problems and estimate when maintenance may be needed.

The basic process is:

| Step | Activity |
|------|----------|
| 1 | Sensors collect machine data |
| 2 | Data is analysed |
| 3 | Unusual behaviour is identified |
| 4 | A maintenance warning is generated |
| 5 | A technician evaluates the warning |
| 6 | An appropriate maintenance action is planned |

Artificial intelligence can help identify patterns in machine data that may be difficult to recognise manually.

However, an AI warning does not automatically prove that a machine has a fault. A qualified person must evaluate the information.

## 4. Worked Workplace Example

A conveyor motor is monitored using a vibration sensor and a temperature sensor.

The following values are fictional and are provided for learning purposes.

| Day | Temperature | Vibration |
|-----|-------------|-----------|
| Monday | 45 °C | 2 mm/s |
| Tuesday | 47 °C | 2.5 mm/s |
| Wednesday | 51 °C | 3.5 mm/s |
| Thursday | 56 °C | 5 mm/s |

Both temperature and vibration are increasing.

An AI-assisted monitoring system identifies this unusual trend and generates a warning.

*Recommended action:*

- Inform the responsible maintenance technician.
- Review the machine data and operating conditions.
- Arrange an inspection according to workplace safety procedures.

The values in this example are not universal safety limits. Actual limits depend on the machine and manufacturer.

## 5. Practice Activity

Imagine that you are responsible for three machines.

Machine A has already stopped working.

Machine B receives maintenance every three months.

Machine C generates a warning because its vibration is increasing.

Identify the maintenance strategy used for each machine before completing the quiz.

## 6. Knowledge Check

### Question 1

Which maintenance strategy uses machine condition data to identify possible problems before a breakdown?

- [( )] Reactive maintenance
- [( )] Preventive maintenance based only on a fixed schedule
- [(X)] Predictive maintenance

[[?]] Think about the use of sensors and machine condition data.

### Question 2

A factory replaces a motor bearing every six months, regardless of its condition. Which maintenance strategy is this?

- [( )] Reactive maintenance
- [(X)] Preventive maintenance
- [( )] Predictive maintenance

[[?]] Think about maintenance at planned time intervals.

### Question 3

Which statements about AI-assisted predictive maintenance are correct? Select all correct answers.

- [[X]] Sensors collect information about machine conditions.
- [[ ]] AI can guarantee that machines will never fail.
- [[X]] AI can help identify unusual patterns in machine data.
- [[ ]] AI completely replaces maintenance technicians.
- [[X]] Qualified technicians must evaluate AI warnings.

[[?]] Remember that AI supports human decisions but does not replace human responsibility.

## 7. Summary

- Reactive maintenance takes place after a machine fails, while preventive maintenance follows a planned schedule.
- Predictive maintenance uses machine condition data to identify possible problems before failure.
- AI supports maintenance decisions, but qualified humans remain responsible for safe actions.

## 8. References

- U.S. Department of Energy (2010). Operations and Maintenance Best Practices: A Guide to Achieving Operational Efficiency, Release 3.0.
- LiaScript (n.d.). [LiaScript Documentation](https://liascript.github.io/).

<!-- CHECK: Verify the technical reference before final submission. -->

## 9. Licence and AI Declaration

*Author:* Joban Singh

*Licence:* [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

*Image credits:* No external images are used in this learning nugget.

*AI declaration:* ChatGPT (OpenAI) was used to support the development of the learning content, workplace examples, quiz questions and LiaScript code. The author is responsible for reviewing the technical accuracy, educational suitability and final content.

*Data declaration:* The workplace scenario and sensor measurements are fictional and are used for educational purposes only.

*End of Nugget 1*
