# Basic SSRF against another back-end system

## Lab Information
- Vulnerability section: Server-side request forgery (SSRF)
- Difficulty: Apprentice

## 1. Lab Objective

Scan the internal `192.168.0.X` range on port `8080`, locate the administration interface, and delete the user `carlos` through the stock checker.

## 2. Vulnerability Explanation

The stock checker makes server-side requests to attacker-controlled URLs. An internal address range can therefore be enumerated through the application, exposing a second back-end service that is not directly reachable.

## 3. Solution Walkthrough

1. Intercept a normal stock-check request and identify the `stockApi` parameter.

   ![Stock-check request](img/1.png)

2. Send the request to Intruder and vary the final octet of `192.168.0.1:8080` from 1 through 255.

   ![Intruder configuration](img/2.png)

3. Compare the responses and identify the host that returns an administration interface.

   ![Discovered back-end host](img/3.png)

4. Inspect the administration response to identify the delete route.

   ![Administration response](img/4.png)

5. Request `/admin/delete?username=carlos` on the discovered host through `stockApi`.

   ![Delete request](img/5.png)

## 4. Python Script

`exploit.py` prints candidate `stockApi` URLs for the internal range. It accepts `--prefix` (default `192.168.0`), `--port` (default `8080`), `--start` (default `1`), `--end` (default `255`), and `--path` (default `/admin`). The script only generates candidate URLs and does not scan or send requests.

## Supporting Files

- `exploit.py` generates the lab-specific internal-host candidates.
- `img/` contains the walkthrough screenshots embedded above.
