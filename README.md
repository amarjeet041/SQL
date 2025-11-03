# 🏙️ Smart City Traffic Management System (SCTMS)

## 📘 Overview

The **Smart City Traffic Management System (SCTMS)** is a PL/SQL-based
project designed to automate the detection and recording of traffic
violations such as **over-speeding** and **red-light jumping**.\
It uses **database triggers** and **stored procedures** to automatically
log vehicle movements and generate penalty records in real-time.

------------------------------------------------------------------------

## 🎯 Objective

To develop a database-driven system that: - Monitors vehicle movement. -
Detects traffic rule violations automatically. - Generates penalty
records without manual intervention.

------------------------------------------------------------------------

## ⚙️ Technologies Used

  -----------------------------------------------------------------------
  Component                          Technology
  ---------------------------------- ------------------------------------
  **Database**                       Oracle / MySQL

  **Language**                       PL/SQL

  **Concepts Used**                  Tables, Sequences, Procedures,
                                     Triggers, Foreign Keys

  **Interface**                      SQL\*Plus / Oracle SQL Developer

  **Platform**                       Windows / Linux
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🧩 Database Design

**Tables:** 1. **VEHICLE** -- Stores vehicle details.\
2. **TRAFFIC_SIGNAL** -- Stores signal location and current status
(RED/GREEN).\
3. **TRAFFIC_LOG** -- Records vehicle movements and speeds.\
4. **VIOLATION** -- Logs detected traffic rule violations.

------------------------------------------------------------------------

## 🗂️ Schema Structure

``` sql
CREATE TABLE VEHICLE (
    VEHICLE_NO VARCHAR(10) PRIMARY KEY,
    OWNER_NAME VARCHAR(50),
    VEHICLE_TYPE VARCHAR(20),
    CONTACT_NO VARCHAR(15)
);

CREATE TABLE TRAFFIC_SIGNAL (
    SIGNAL_ID INT PRIMARY KEY AUTO_INCREMENT,
    LOCATION VARCHAR(50),
    SIGNAL_STATUS VARCHAR(10)
);

CREATE TABLE TRAFFIC_LOG (
    LOG_ID INT PRIMARY KEY AUTO_INCREMENT,
    VEHICLE_NO VARCHAR(10),
    SIGNAL_ID INT,
    ENTRY_TIME DATETIME,
    SPEED DECIMAL(5,2),
    FOREIGN KEY (VEHICLE_NO) REFERENCES VEHICLE(VEHICLE_NO),
    FOREIGN KEY (SIGNAL_ID) REFERENCES TRAFFIC_SIGNAL(SIGNAL_ID)
);

CREATE TABLE VIOLATION (
    V_ID INT PRIMARY KEY AUTO_INCREMENT,
    VEHICLE_NO VARCHAR(10),
    SIGNAL_ID INT,
    VIOLATION_TYPE VARCHAR(50),
    PENALTY_AMOUNT DECIMAL(8,2),
    VIOLATION_DATE DATETIME,
    FOREIGN KEY (VEHICLE_NO) REFERENCES VEHICLE(VEHICLE_NO),
    FOREIGN KEY (SIGNAL_ID) REFERENCES TRAFFIC_SIGNAL(SIGNAL_ID)
);
```

------------------------------------------------------------------------

## 🔄 Core Logic

### Procedure -- `LOG_TRAFFIC`

Logs each vehicle's signal crossing with speed and time.

### Trigger -- `CHECK_VIOLATION`

Automatically checks each log entry to: - Record a **Red Light Jump** if
the signal is **RED**. - Record an **Over Speed** violation if speed
exceeds **60 km/h**.

------------------------------------------------------------------------

## 🧠 Sample Test

``` sql
CALL LOG_TRAFFIC(1, 'BR01AB1234', 1, 70);  -- Red light + Over speed
CALL LOG_TRAFFIC(2, 'BR02XY5678', 2, 50);  -- No violation
```

------------------------------------------------------------------------

## 🧾 Expected Output

  Vehicle No   Signal   Violation Type   Penalty   Date
  ------------ -------- ---------------- --------- --------------
  BR01AB1234   1        Red Light Jump   500       Current Date
  BR01AB1234   1        Over Speed       1000      Current Date

------------------------------------------------------------------------

## 🧠 Learning Outcomes

-   Understanding of **PL/SQL procedures, triggers, and sequences**.\
-   Application of **data integrity** through foreign keys and
    constraints.\
-   Experience in **automating decision-making logic** using databases.\
-   Real-world simulation of **traffic management automation**.

------------------------------------------------------------------------

## 📎 Author

**Name:** Amarjeet Kumar\
**UID:** 25MCA20155\
**Branch:** MCA -- 25MCA3(A)\
**Subject:** PL/SQL LAB (25CAP-602)\
**Date:** 30/10/25
