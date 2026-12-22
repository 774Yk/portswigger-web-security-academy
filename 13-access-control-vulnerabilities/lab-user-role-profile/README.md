# User role can be modified in user profile

## 1. Lab overview

The profile update endpoint accepts a user-controlled `roleid` field. Setting it to the administrator role grants access to `/admin`.

## 2. Objective

Log in as `wiener`, change the profile role to administrator, and delete `carlos`.

## 3. Walkthrough

The lab description and administrator-role requirement.

![Walkthrough screenshot 1](img/1.png)

The login POST request.

![Walkthrough screenshot 2](img/2.png)

The login redirect response.

![Walkthrough screenshot 3](img/3.png)

The profile email-update request.

![Walkthrough screenshot 4](img/4.png)

The profile response showing user information.

![Walkthrough screenshot 5](img/5.png)

The modified request containing `roleid=2`.

![Walkthrough screenshot 6](img/6.png)

The updated administrator role.

![Walkthrough screenshot 7](img/7.png)

The administrator delete action.

![Walkthrough screenshot 8](img/8.png)

Log in with `wiener:peter`, then send a JSON profile update containing:

```json
{"email":"test@test.com","roleid":2}
```

After the role changes, request `/admin/delete?username=carlos`.

## 4. Python script

`exploit.py` logs in with the lab credentials, submits the lab-specific JSON role update, and requests the delete endpoint. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
