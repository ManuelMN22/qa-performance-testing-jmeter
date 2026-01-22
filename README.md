# QA Performance Testing - JMeter

Performance testing project using Apache JMeter to execute load tests in both GUI and command-line (headless) modes, including result files and HTML reports.

##  What is covered

- Load testing with Apache JMeter
- Thread Group configuration
- HTTP Request sampler
- Response assertions
- GUI execution for test validation
- Command-line execution (headless mode)
- Results file (.jtl)
- HTML performance report

## Tools and Technologies

- Apache JMeter
- Java 11
- JSONPlaceholder (public mock API)

## How to run the tests

Run the test in non-GUI mode:
`jmeter -n -t test-plans/basic-load-test.jmx -l results/results.jtl`

Generate HTML report:
`jmeter -g results/results.jtl -o reports/html-report`

## Project structure

test-plans/
results/
reports/
README.md

## Notes

This project uses a public mock API. The load test is intended for learning and demonstration purposes only.