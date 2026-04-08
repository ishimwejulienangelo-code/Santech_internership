# Assessment 2 — Connection Between PHP, IoT and Database

---

## Overview

| | |
|---|---|
| **Title** | Connection Between PHP, IoT and Database |
| **Date** | March 2026 |
| **Status** | Completed |

---

## Task Description

I was tasked with understanding and demonstrating how PHP, IoT devices, and a database can work together as a complete system. The goal was to show how data collected by IoT sensors can be sent to a server, processed using PHP, and stored in a database — creating a full data pipeline from physical device to digital storage.

---

## My Approach

1. I started by understanding the role of each component — IoT devices collect real-world data (such as temperature or motion), PHP acts as the server-side language that receives and processes that data, and the database (MySQL) stores it for later retrieval or display.
2. I then studied how an IoT device sends data to a PHP script via HTTP requests (GET or POST), and how the PHP script validates and inserts that data into a MySQL database table.
3. Finally, I put it all together by mapping the full flow: IoT sensor → HTTP request → PHP script → MySQL database → data displayed on a web page, showing how each layer depends on and communicates with the next.

---

## Reflection

| | |
|---|---|
| **What went well** | I was able to clearly understand how the three technologies connect and depend on each other. The concept of a data pipeline from a physical sensor to a web interface became very clear once I mapped it step by step. |
| **What was challenging** | Understanding how to structure the HTTP request from the IoT device so that the PHP script could correctly receive and parse the data was initially confusing, especially handling different request methods. |
| **What I'd improve** | I would build a working prototype using an Arduino or Raspberry Pi sending real sensor data to a live PHP and MySQL server, to experience the full pipeline hands-on rather than just theoretically. |

---

[Back to Assessments](index.md)
