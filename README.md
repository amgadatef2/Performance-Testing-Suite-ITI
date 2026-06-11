# OrangeHRM Performance Testing Project

## Overview

This project contains performance testing scenarios for the OrangeHRM Demo application. The goal is to evaluate the application's performance, scalability, reliability, and stability under different workload conditions using Apache JMeter.

The testing strategy covers critical business workflows such as user authentication, employee management, attendance tracking, leave processing, and dashboard data loading.

---

## Application Under Test

**OrangeHRM Demo**

Modules Covered:

- User Authentication
- Dashboard
- PIM (Employee Management)
- Employee Profile Management
- Time & Attendance
- Leave Management

---

## Test Scenarios

### 1. User Authentication

**Workflow:** Concurrent Login Spike

**Test Type:** Spike Test

**Description:**
Simulate more than 100 employees logging into the system simultaneously during peak working hours.

**KPIs:**

- Login response time < 2 seconds
- Zero login failures during spikes
- Stable session management

---

### 2. Dashboard (Home)

**Workflow:** Multi-Widget Data Loading

**Test Type:** Load Test

**Description:**
Evaluate dashboard performance while loading multiple widgets such as Buzz, My Actions, and Quick Launch.

**KPIs:**

- Dashboard rendering time < 3 seconds
- CPU utilization < 70%
- Stable performance during repeated refreshes

---

### 3. PIM (Employee Management)

**Workflow:** Directory Advanced Filtering

**Test Type:** Load Test

**Description:**
Execute advanced employee searches using multiple filters such as Employee Name, Location, and Job Title.

**KPIs:**

- Search execution time < 2.5 seconds
- Consistent response times
- Efficient database query handling

---

### 4. Employee Profile Management

**Workflow:** Mass Onboarding & Upload

**Test Type:** Stress Test

**Description:**
Simulate HR administrators creating employee records and uploading profile photos under heavy load.

**KPIs:**

- Determine maximum upload capacity
- Monitor disk I/O performance
- Measure write latency during peak uploads

---

### 5. Time & Attendance

**Workflow:** Bulk Timesheet Submission

**Test Type:** Endurance Test

**Description:**
Simulate continuous timesheet submissions for six hours to evaluate long-term system stability.

**KPIs:**

- No memory leaks
- Stable resource utilization
- 100% database transaction integrity

---

### 6. Leave Management

**Workflow:** Balance Calculation Engine

**Test Type:** Load Test

**Description:**
Simulate leave approval workflows that trigger balance recalculation and notification generation.

**KPIs:**

- Processing time < 1.5 seconds
- Reliable notification delivery
- Stable performance under load

---

## Performance Metrics

The following metrics are monitored throughout test execution:

- Response Time
- Throughput
- Error Rate
- Transactions Per Second (TPS)
- CPU Usage
- Memory Consumption
- Disk I/O
- Active Users
- Database Performance

---


## Prerequisites

- Java 11 or later
- Apache JMeter 5.6+
- JMeter Plugins Manager

---

## Running Tests

Execute a test plan from the command line:

```bash
jmeter -n -t TestPlan.jmx -l results.jtl
```

Generate an HTML report:

```bash
jmeter -g results.jtl -o Report
```

---

## Success Criteria

- Login response time below 2 seconds
- Dashboard load time below 3 seconds
- Search response time below 2.5 seconds
- Leave processing below 1.5 seconds
- Error rate less than 1%
- No memory leaks during endurance testing
- Stable resource utilization under expected load

--
## Tools Used

- Apache JMeter
- JMeter Plugins
- CSV Data Set Config
- HTML Dashboard Reports
- GitHub
