This page is for load testing and performance testing results and improvements in app. 

concurrent requests for server in k6
```js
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
      vus: 400,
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

Testing Request rate (RPS)

```js
import http from "k6/http";
import { check } from "k6";
import exec from "k6/execution";

export const options = {
  thresholds: {
    http_req_failed: ["rate<0.01"], // http errors should be less than 1%
    http_req_duration: ["p(95)<1000"], // 95% of requests should be below 1000ms
  },

  scenarios: {
    request_rate: {
      executor: "constant-arrival-rate",
      preAllocatedVUs: 20,
      rate: 890,
      timeUnit: "1s",
      duration: "30s",
      maxVUs: 825,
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