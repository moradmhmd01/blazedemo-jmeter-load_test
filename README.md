# Flight Booking System Performance Analysis (Apache JMeter)

## 📌 Project Overview
This project contains a performance and load testing suite designed to evaluate the scalability, stability, and bottleneck limits of the `BlazeDemo` flight reservation web application. By simulating concurrent user behavior, this test captures critical performance metrics across the entire transactional checkout funnel.

---

## 🛠️ Tech Stack & Tools
* **Testing Tool:** Apache JMeter
* **Protocol:** HTTP/HTTPS
* **Analysis Metrics:** Throughput (RPS), Latency, Response Time Percentiles (90%, 95%, 99% Lines), Error Rate.

---

## 🔄 Test Scenario & Workflow
The test scenario executes 102 concurrent end-to-end user journeys containing three core transactional samplers:
1. **Reserve Request (`reserve.php`):** Submitting origin and destination parameters to fetch available flights.
2. **Purchase Request (`purchase.php`):** Navigating to the checkout submission form for passenger booking details.
3. **Confirmation Request (`confirmation.php`):** Finalizing the transaction and verifying database booking success.

---

## 📊 Performance Metrics & Findings

### Test Execution Summary
| KPI Metric | Value Measured | Status |
| :--- | :--- | :--- |
| **Total Executed Samples** | 306 Requests | Success |
| **Error Rate** | **0.00%** | Passed |
| **Total Combined Throughput** | **19.4 requests/sec** | Stable |
| **Received Network Bandwidth**| 129.22 KB/sec | Highly Efficient |

### Detailed Transaction Breakdown
| Transaction Label | # Samples | Average Time | 90% Line | 95% Line | Error % | Throughput |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Reserve Request` | 102 | 749 ms | 844 ms | 1000 ms | 0.00% | 9.5/sec |
| `Purchase Request` | 102 | 500 ms | 554 ms | 577 ms | 0.00% | 10.3/sec |
| `Confirmation Request` | 102 | 507 ms | 590 ms | 612 ms | 0.00% | 10.2/sec |

---

## 💡 Key Architectural Insights

* **Server Resiliency:** Under high concurrent user pressure, the backend application layer proved highly stable, maintaining a pristine **0.00% error rate** over all 306 transactional cycles.
* **The Performance Bottleneck:** The initial `Reserve Request` layer acted as the primary system bottleneck, showing an average response time latency of **749 ms** and climbing to a 95th-percentile line of exactly **1000 ms**. This indicates that processing database lookup queries for flights creates significantly more system overhead than handling the checkout submission logic.
* **Optimized Checkout Funnel:** Both the purchase form rendering and final flight confirmation queries executed quickly, remaining highly consistent at an average response rate of **~500 ms**.

---

## 🚀 How to Run the Script Locally
1. Download and install **Apache JMeter**.
2. Clone this repository to your machine.
3. Open JMeter, navigate to `File > Open`, and select the `.jmx` script file located within this project folder.
4. Add your preferred Listeners (*View Results Tree*, *Aggregate Report*) to monitor execution.
5. Click the green **Run** icon to execute the performance test suite.
