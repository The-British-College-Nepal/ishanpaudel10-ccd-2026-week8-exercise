# Week 8 AWS Elastic Beanstalk Deployment Evidence

- **Student Name:** Ishan Paudel
- **Student ID:** c7576136
- **AWS Region:** Sydney (ap-southeast-2)
- **Elastic Beanstalk URL:** http://ccd-week8-calculator-env.eba-s6zdzdcs.ap-southeast-2.elasticbeanstalk.com/
- **POST `/api/calculate` Tested:** Yes. `add`, a=9, b=2 returned HTTP 201 with result 11.0 and timestamp `2026-12-19T07:58:16.628436366Z`.
- **Cleanup Confirmed (EB Environment Terminated):** Yes. EB reported successful termination and removed the EC2 instance, EIP, and security group. Application deletion was requested; the application list is empty.

## Reflection & Observations
1. GET `/api/{operation}` is an idempotent query that calculates without adding a history record. POST `/api/calculate` changes state by recording a calculation in history, so repeating it can create another record.
2. Against the live Beanstalk URL, RestApiClient sent add(9, 2). POST returned 201 and result 11.0; GET `/api/history` returned 200 with the same record.
3. HTTP 200 means a request succeeded, 201 means the POST created a record, and 400 indicates an invalid request. These statuses let clients distinguish successful retrieval or creation from an input error.
4. Maven packaged the executable JAR and all five local tests passed using Corretto 21. Maven and Java were not on PATH, so the approved local Maven and Corretto downloads were used. The default local port 5000 was occupied; the local smoke test used port 5010. The Beanstalk deployment reached health OK.
5. Terminating the temporary environment stopped its running resources and helps avoid ongoing charges after the lab. EB events showed successful termination and deletion of the EIP and security group; the EC2 console showed the instance as Terminated. The application list showed no applications.

## Live sample response
`{"operation":"add","a":9.0,"b":2.0,"result":11.0,"timestamp":"2026-12-19T07:58:16.628436366Z"}`
