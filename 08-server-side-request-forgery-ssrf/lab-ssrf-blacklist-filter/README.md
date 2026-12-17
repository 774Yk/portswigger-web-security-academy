# SSRF with blacklist-based input filter

## Lab Information
- Vulnerability section: Server-side request forgery (SSRF)
- Difficulty: Practitioner

## 1. Lab Objective

Bypass weak SSRF blacklist checks, reach the local administration interface, and delete the user `carlos`.

## 2. Vulnerability Explanation

The application blocks familiar localhost representations and a direct `/admin` path, but the validation is incomplete. Alternate loopback notation and case variation can reach the same internal resource without matching the blacklist entries.

## 3. Solution Walkthrough

1. Capture the stock-check request and identify the `stockApi` value.

   ![Stock-check feature](img/1.png)

The next screenshot shows the control used to submit the stock-check request.

   ![Stock-check control](img/2.png)

The original request is shown next before the loopback value is changed.

   ![Original request](img/3.png)

2. Confirm that direct `127.0.0.1` or `localhost` requests are rejected.

   ![Blocked loopback forms](img/4.png)

The response below shows the blacklist rejecting the direct loopback forms.

   ![Blacklist response](img/5.png)

3. Use an alternate loopback representation such as `http://127.1` and observe that the internal server becomes reachable.

   ![Alternate loopback response](img/6.png)

4. The `/admin` path is still filtered, so use case variation such as `/ADMIN` to bypass the path comparison.

   ![Case variation bypass](img/7.png)

5. Request `/ADMIN/delete?username=carlos` through `stockApi`.

   ![Administration access](img/8.png)

The next screenshot shows the deletion request sent through the exposed administration route.

   ![Delete request](img/9.png)

## 4. Python Script

`exploit.py` prints the lab-specific bypass URLs. It accepts `--loopback` (default `127.1`), `--path` (default `/ADMIN`), and `--username` (default `carlos`). The script only formats the candidate URLs and does not send requests.

## Supporting Files

- `exploit.py` builds the alternate-loopback and case-variant SSRF URLs.
- `img/` contains the walkthrough screenshots embedded above.
