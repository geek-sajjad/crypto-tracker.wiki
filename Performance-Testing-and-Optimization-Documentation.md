# Performance Testing and Optimization Documentation

## Introduction

This document outlines the process of performance testing and optimizing the Crypto tracker application. The primary objective is to measure Requests Per Second (RPS) using k6, identify bottlenecks, and implement optimizations to enhance the server's RPS.

**Testing tool**: All tests are scripted using the k6 tool. The scripts for each test are provided below the documentation.
## Before Optimization

### 1. Testing System Throughput (RPS)
#### Test Goal:
Validate the server's ability to handle 900 requests per second under the condition 'p(95) < 1000ms' indicating that 95 percent of requests receive a response in less than 1 second.

**Note**: This is achieved by incrementally increasing virtual users (VUs) in 5 stages to prevent the server from going into shock.

#### Test Configuration

- **Endpoint**: `/tracker`
- **Method**: `POST`
- **Duration**: 1m40s
- **Max Virtual Users**: 500
- **Target RPS**: 900
- **Stages**: 5
- **Script**: [k6/request-rate.js](#1-system-throughput-rps-script)

#### Results

| Metric                  | Value  |
|-------------------------|--------|
| Iterations              | 74825  |
| Requests Per Second (RPS)| 747    |
| Min Response Time       | 101 ms |
| Average Response Time   | 112 ms |
| Max Response Time       | 181 ms |
| 95% Of Response Times   | 129 ms |
| Error Rate              | 0%     |
| VUS                     | 96     |
| VUS_MAX                 | 158    |

### 2. Testing Critical Concurrent Requests

#### Target: Create Price Alert Request
#### Test Goal:
Achieve the maximum number of concurrent requests (VUs) that a server can handle, with the condition "p(95) < 1000ms" (indicating that 95 percent of the requests respond within less than 1 second).

#### Test Configuration

- **Endpoint**: `/tracker`
- **Method**: `POST`
- **Duration**: 30s
- **VUS**: 500
- **Thresholds**: `rate<0.01`, `p(95)<1000`
- **Script**: [k6/concurrent.js](#2-critical-concurrent-request)

#### Results

| Metric                  | Value  |
|-------------------------|--------|
| Iterations              | 29308  |
| Requests Per Second (RPS)| 966    |
| Min Response Time       | 261 ms |
| Average Response Time   | 513 ms |
| Max Response Time       | 877 ms |
| 95% Of Response Times   | 560 ms |
| Error Rate              | 0%     |
| VUS                     | 500    |


### 3. Identify Bottlenecks

- **HTTP Requests**: For every creation request, the server sends an HTTP request to fetch the cryptocurrency price for validation. However, the cryptocurrency price can be cached in Redis, eliminating the need for the server to fetch it. This can lead to a faster response time for the creation request.


## Optimization Steps

### 1. Caching Strategy

- **Action Taken**: Cached crypto price response for 30 minutes in the Redis store.
- **Results**: Reduced response time by 100ms.

## After Optimization
### 1. Testing System Throughput (RPS)
#### Test Configuration
All the test configurations and conditions are the same as those in the above test.

#### Results

| Metric                  | Value |
|-------------------------|-------|
| Iterations              | 74917 |
| Requests Per Second (RPS)| 749   |
| Min Response Time       | 2 ms  |
| Average Response Time   | 12 ms |
| Max Response Time       | 115 ms|
| 95% Of Response Times   | 28 ms |
| Error Rate              | 0%    |
| VUS                     | 7     |
| VUS_MAX                 | 91    |

### 2. Testing Critical Concurrent Requests

#### Test Configuration
All the test configurations and conditions are the same as those in the above test.

#### Results

| Metric                  | Value |
|-------------------------|-------|
| Iterations              | 29085 |
| Requests Per Second (RPS)| 957   |
| Min Response Time       | 84 ms |
| Average Response Time   | 517 ms|
| Max Response Time       | 976 ms|
| 95% Of Response Times   | 637 ms|
| Error Rate              | 0%    |
| VUS                     | 500   |

## Conclusion

In the "system throughput (RPS)" test, a remarkable 95% reduction in response time was observed, dropping from 129ms to 28ms—an enhancement of approximately 100ms in response speed. Surprisingly, this improvement did not affect the system RPS in the "Critical Concurrent Requests" test, with results remaining consistent.
## Tests Scripts
### 1. System Throughput (RPS) script:

``` js
import http from "k6/http";
import { check } from "k6";
import exec from "k6/execution";

export const options = {
  discardResponseBodies: true,

  thresholds: {
    http_req_failed: ["rate<0.01"], // http errors should be less than 1%
    http_req_duration: ["p(95)<1000"], // 95% of requests should be below 1000ms
  },

  scenarios: {
    request_rate: {
      executor: "ramping-arrival-rate",
      preAllocatedVUs: 20,
      startRate: 300,
      timeUnit: "1s",
      maxVUs: 500,

      stages: [
        // Start 300 iterations per `timeUnit` for the first minute.
        { target: 300, duration: "10s" },

        // Linearly ramp-up to starting 500 iterations per `timeUnit` over the following 30s.
        { target: 500, duration: "10s" },

        { target: 700, duration: "10s" },

        { target: 900, duration: "10s" },

        { target: 900, duration: "1m" },
      ],
    },
  },
};

export default function () {
  const url = "http://localhost:3000/tracker";

  const payload = JSON.stringify({
    cryptoName: "bitcoin",
    priceThreshold: 50000,
    type: "increase",
    notifyEmail: `user${exec.vu.idInInstance}-iteration${exec.vu.iterationInInstance}sajad@me.com`,
  });

  const params = {
    headers: {
      "Content-Type": "application/json",
    },
  };

  const res = http.post(url, payload, params);

  check(res, {
    "is status 201": (r) => r.status === 201,
  });
}

```


### 2. Critical Concurrent Request:

``` js
import http, { head } from "k6/http";
import { check, sleep } from "k6";
import exec from "k6/execution";

export const options = {
  thresholds: {
    http_req_failed: ["rate<0.01"], // http errors should be less than 1%
    http_req_duration: ["p(95)<1000"], // 95% of requests should be below 1000ms
  },

  scenarios: {
    concurrent: {
      executor: "constant-vus",
      vus: 500,
      duration: "30s",
    },
  },
};

export default function () {
  const url = "http://localhost:3000/tracker";

  const payload = JSON.stringify({
    cryptoName: "bitcoin",
    priceThreshold: 50000,
    type: "increase",
    notifyEmail: `user${exec.vu.idInInstance}-iteration${exec.vu.iterationInInstance}sajad@me.com`,
  });

  const params = {
    headers: {
      "Content-Type": "application/json",
    },
  };

  const res = http.post(url, payload, params);

  check(res, {
    "is status 201": (r) => r.status === 201,
  });
}

```
