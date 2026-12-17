# SSRF with filter bypass via open redirection vulnerability

## Lab Information
- Vulnerability section: Server-side request forgery (SSRF)
- Difficulty: Practitioner

## 1. Lab Objective

Use an open redirect in the local application to make the restricted stock checker reach an internal administration interface and delete `carlos`.

## 2. Vulnerability Explanation

The stock checker accepts only local application paths, but a local `nextProduct` route redirects to a URL supplied in its `path` parameter. Supplying the internal administrator URL as the redirect destination turns the open redirect into an SSRF filter bypass.

## 3. Solution Walkthrough

1. Capture the stock-check request and confirm the local `stockApi` path.

   ![Stock-check feature](img/1.png)

The lab application and its stock-check control are shown in the next screenshot.

   ![Lab application](img/2.png)

The original stock request and application state are shown before inspecting the redirecting route.

   ![Original stock request](img/3.png)

2. Confirm that the stock endpoint is reachable and inspect the navigation controls for a redirecting route.

   ![Stock endpoint](img/4.png)

The following image shows the endpoint response before the redirect route is selected.

   ![Next-product control](img/5.png)

The next screenshot shows the control that exposes the redirecting product route.

   ![Redirect parameter](img/6.png)

The redirect parameter is visible here before it is adapted for the internal destination.

3. Build the local redirect path with the internal administration destination:

   `/product/nextProduct?currentProductId=1&path=http://192.168.0.12:8080/admin`

   ![Open redirect to the internal admin page](img/7.png)

4. Place the redirect path in `stockApi`, encoding the nested ampersand as needed.

   ![SSRF through the open redirect](img/8.png)

5. Inspect the internal response for the delete route and update the redirect destination to `/admin/delete?username=carlos`.

   ![Delete route](img/9.png)

The final screenshot shows the deletion request built from the discovered route.

   ![Final delete request](img/10.png)

## 4. Python Script

`exploit.py` prints the local open-redirect paths used as `stockApi`. It accepts `--internal-host` (default `192.168.0.12:8080`), `--product-id` (default `1`), and `--username` (default `carlos`). The script only formats the redirect URLs and does not send requests.

## Supporting Files

- `exploit.py` builds the lab-specific open-redirect SSRF paths.
- `img/` contains the walkthrough screenshots embedded above.
