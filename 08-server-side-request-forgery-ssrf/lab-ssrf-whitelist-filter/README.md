# SSRF with whitelist-based input filter

## 1. Lab Overview

The stock-check feature fetches a URL supplied by the user, but a whitelist is intended to restrict requests to the shop domain. The objective is to bypass the URL validation, reach the internal administration interface, and delete the user `carlos`.

## 2. Objective

Use a URL parsing discrepancy to make the whitelist accept the shop host while the backend follows a request to the local server.

## 3. Walkthrough

### Inspect the stock request

Send a normal stock-check request to identify the `stockApi` parameter. A direct request to `http://localhost/admin` is rejected because the host is not on the allowlist.

![Whitelist rejection for the wrong domain](img/error_wrong_domain.png)

### Bypass the whitelist

Use the accepted shop hostname together with a fragment marker encoded in the authority portion. The resulting value keeps the allowlisted host visible to validation while directing the backend request to the local server:

```text
http://localhost%23@stock.weliketoshop.net/admin
```

![SSRF whitelist bypass response](img/ssrf_bypass.png)

The response exposes the internal administration interface and the link needed to remove the target user.

![Link to delete the target user](img/find_link.png)

### Delete the user

Request the exposed deletion path through the same stock-check mechanism, using the lab's target username:

```text
http://localhost%23@stock.weliketoshop.net/admin/delete?username=carlos
```

![Delete-user request](img/delete_user.png)

The next image shows the resulting confirmation after the deletion request.

![Lab success confirmation](img/success.png)

## 4. Python Script

`exploit.py` submits the lab-specific `stockApi` value, follows the lab host supplied through `--host`, and checks the returned page for the success message. It uses the encoded fragment marker and the internal deletion path described above.

Usage:

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```

Arguments:

- `--host`: Lab base URL. This argument is required.
- `--proxy`: Optional HTTP proxy URL for inspecting the request, such as `http://127.0.0.1:8080`.
