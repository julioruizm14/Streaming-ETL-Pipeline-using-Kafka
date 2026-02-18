# Streaming ETL Pipeline: Toll Plaza Traffic Data

## Project Overview
This project implements a streaming data pipeline to analyze road traffic data for a national highway network. The goal is to de-congest highways by collecting real-time data from toll plazas and storing it for analysis.

As a Data Engineer, I have built a pipeline that performs the following:
- Ingests streaming vehicle data (ID, type, timestamp, toll plaza ID).
- Buffers the data using Apache Kafka.
- Consumes the data using Python.
- Loads the transformed data into a MySQL database.

## Architecture
- Source: Traffic Simulator (toll_traffic_generator.py)
- Message Broker: Apache Kafka (KRaft mode)
- Consumer: Python Script (streaming-data-reader.py)
- Destination: MySQL Database

## Installation & Setup
1. Database Setup
Start your MySQL server and run the following commands to set up the storage:
```MySQL
-- Connect to MySQL
mysql -u root -p

-- Create the database
CREATE DATABASE tolldata;

-- Select the database
USE tolldata;

-- Create the table for streaming data
CREATE TABLE livetolldata (
    timestamp DATETIME,
    vehicle_id INT,
    vehicle_type CHAR(15),
    toll_plaza_id SMALLINT
);
```

2. Kafka Setup (KRaft Mode)
Download and configure Kafka.

```Bash
# Download Kafka
wget https://archive.apache.org/dist/kafka/3.7.0/kafka_2.12-3.7.0.tgz

# Extract
tar -xzf kafka_2.12-3.7.0.tgz
cd kafka_2.12-3.7.0

# Generate Cluster UUID
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

# Format Log Directories
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties

# Start Kafka Server
bin/kafka-server-start.sh config/kraft/server.properties
```

3. Python Dependencies
Install the required drivers for Kafka and MySQL.

```Bash
pip3 install kafka-python
pip3 install mysql-connector-python==8.0.31
```

Configuration
Before running the scripts, you must configure the connection details in the Python files to match your environment.

Open streaming-data-reader.py.

Update the Database Connection section with your credentials.

Usage
Follow these steps to start the pipeline.

Step 1: Create the Kafka Topic
Open a new terminal in the Kafka directory:

```Bash
bin/kafka-topics.sh --create --topic toll --bootstrap-server localhost:9092
```

Step 2: Start the Producer (Traffic Generator)
This script simulates vehicle traffic and sends data to Kafka.

```Bash
python3 toll_traffic_generator.py
```

Step 3: Start the Consumer (Data Reader)
This script reads from Kafka and saves data to MySQL. Open a new terminal window:

```Bash
python3 streaming-data-reader.py
```

Verification
To verify that the pipeline is working, connect to your MySQL database and check the records:

```SQL
USE tolldata;
SELECT * FROM livetolldata LIMIT 10;
```
You should see rows of vehicle data appearing in real-time.


## Credit

This is part of a course from IBM Skills Network. Lab Authors: Ramesh Sannareddy, Lavanya T S
