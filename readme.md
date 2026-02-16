# Video View Counting Prototype

This document outlines the prototype architecture for a video view counting system. The design focuses on capturing and aggregating unique video views, using Kafka and a rule engine, along with a write-ahead log (WAL) for resilience.

## Architecture Flow

1. **User Interaction**:
   A user clicks on a video, triggering a "view" event sent to the web server.

2. **Web Server**:
   The web server receives the event and publishes it to a Kafka topic called "Raw Events."

3. **Processing Server**:
   The processing server consumes raw events from Kafka and logs them in a write-ahead log (WAL) to ensure durability.

4. **Rule Engine**:
   The events are processed by a rule engine (e.g., Grule or Zen-Go) to filter and deduplicate views.

5. **Kafka Processed Topic**:
   After processing, filtered events are published to a second Kafka topic called "Processed Events."

6. **Database**:
   The processed events are consumed from Kafka and written into the database as aggregated view counts.

## Diagram

![Architecture Diagram](./digram.png)

## Components

* **User**: Initiates the interaction by watching a video.
* **Web Server**: Handles incoming events from the user and publishes them to Kafka.
* **Kafka**: Acts as a distributed log, storing both raw and processed events.
* **Processing Server**: Consumes raw events, logs them in WAL, and processes them through the rule engine.
* **Rule Engine**: Applies logic to filter and deduplicate views.
* **Database**: Stores the final aggregated view counts for later reporting.

## Setup Instructions

1. Set up Kafka with two topics: "Raw Events" and "Processed Events."
2. Implement a web server to receive user events and produce them to Kafka.
3. Develop a processing server that reads from Kafka, logs events in a WAL, and runs rules via the rule engine.
4. Persist processed data to a database for aggregated view counts.

---
