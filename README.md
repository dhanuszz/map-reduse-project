# MapReduce Project

## Project Title
Distributed Data Processing Using MapReduce

## Overview
This project demonstrates the implementation of the MapReduce programming model for processing large datasets efficiently. MapReduce divides the computation into two phases:

- **Map Phase:** Processes input data and generates key-value pairs.
- **Reduce Phase:** Aggregates the intermediate key-value pairs to produce the final output.

The project simulates distributed data processing and is suitable for handling large-scale text or log data.

---

## Features

- Implements Map and Reduce functions
- Processes large text files
- Counts word occurrences
- Supports distributed data processing concepts
- Simple and easy-to-understand implementation
- Well-structured modular code

---

## Technologies Used

- Python 3.x
- Hadoop Streaming (Optional)
- VS Code / PyCharm
- Windows/Linux

---

## Project Structure

```
MapReduce_Project/
│
├── mapper.py
├── reducer.py
├── input.txt
├── output.txt
├── README.md
└── requirements.txt
```

---

## How It Works

### Step 1: Input
The input file contains text data.

Example:

```
hello world
hello map reduce
map reduce example
```

### Step 2: Mapper

The mapper reads each line and emits:

```
hello 1
world 1
hello 1
map 1
reduce 1
map 1
reduce 1
example 1
```

### Step 3: Shuffle and Sort

The system groups identical keys:

```
example -> 1
hello -> 1,1
map -> 1,1
reduce -> 1,1
world -> 1
```

### Step 4: Reducer

The reducer sums the values.

Final Output:

```
example 1
hello 2
map 2
reduce 2
world 1
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/MapReduce_Project.git
```

Navigate to the project folder:

```bash
cd MapReduce_Project
```

---

## Running the Project

### Without Hadoop

Run the mapper:

```bash
python mapper.py < input.txt
```

Run mapper and reducer together:

```bash
python mapper.py < input.txt | sort | python reducer.py
```

---

### Using Hadoop Streaming

```bash
hadoop jar hadoop-streaming.jar \
-mapper mapper.py \
-reducer reducer.py \
-input input.txt \
-output output
```

---

## Sample Input

```
apple banana apple
banana orange
apple orange
```

## Sample Output

```
apple 3
banana 2
orange 2
```

---

## Applications

- Word Count
- Log Analysis
- Search Engines
- Data Mining
- Big Data Analytics
- Social Media Analysis
- Recommendation Systems

---

## Advantages

- Scalable
- Fault Tolerant
- Parallel Processing
- Efficient for Large Datasets
- Easy to Extend

---

## Future Enhancements

- Integrate Apache Hadoop Cluster
- Add Apache Spark Support
- Process Real-Time Streaming Data
- Develop a Web Dashboard
- Deploy on Cloud Platforms

---

## Author

**Name:** Dhanush G

---

## License

This project is intended for educational purposes.
