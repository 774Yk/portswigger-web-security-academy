# Clickjacking with form input data prefilled from a URL parameter

## Lab Information
- Vulnerability section: Clickjacking
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input

## 1. Lab Objective

Change the victim email address by preloading an attacker-controlled value and clickjacking the update action.

![Prefilled form clickjacking lab description](img/lab_description.png)

## 2. Vulnerability Explanation

The account form accepts an email value from the URL. The iframe preloads ATTACKER_EMAIL, while the decoy is aligned over the Update email button. The victim click submits the prefilled value in the authenticated session.

## 3. Solution Walkthrough

1. Identify the target page and confirm that it can be framed in an authorized lab instance.

![Account form with prefilled email](img/prefilled_form.png)
2. Build the lab-specific HTML proof of concept. The included `clickjacking-lab-02.html` shows the iframe dimensions, opacity, stacking order, decoy text, and target action for this lab. The HTML uses TARGET_HOST and ATTACKER_EMAIL as placeholders.
3. Place the HTML in the exploit server response body. Keep the target iframe above the decoy so the visible label guides the victim while the actual click reaches the framed control.

![Prefilled form clickjacking exploit result](img/exploit_result.png)
4. Align the decoy with the relevant button in the victim browser. For the multistep lab, keep the first and second decoys aligned with the two successive controls.
5. Deliver the stored exploit to the victim. The expected result is the lab-specific action described above.

## 4. Python Script

`exploit.py` accepts the authorized lab host. It discovers the exploit-server link from the lab landing page, stores the matching HTML payload, and requests delivery to the victim. The script uses only this lab's target path, parameters, iframe behavior, and decoy positioning.
