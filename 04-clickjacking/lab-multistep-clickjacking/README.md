# Multistep clickjacking

## Lab Information
- Vulnerability section: Clickjacking
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/clickjacking/lab-multistep

## 1. Lab Objective

Fool the victim into clicking the delete-account control and then the confirmation control.

![Multistep clickjacking account page](img/account_page.png)

## 2. Vulnerability Explanation

The first hidden click activates account deletion and reveals a confirmation dialog. A second decoy is positioned over the confirmation action. Both clicks land in the framed authenticated session, so the sequence defeats the confirmation step as well as the initial clickjacking defense.

## 3. Solution Walkthrough

1. Identify the target page and confirm that it can be framed in an authorized lab instance.
2. Build the lab-specific HTML proof of concept. The included `clickjacking-lab-05.html` shows the iframe dimensions, opacity, stacking order, decoy text, and target action for this lab. The HTML keeps separate first- and second-click coordinates and uses TARGET_HOST as a placeholder.
3. Place the HTML in the exploit server response body. Keep the target iframe above the decoy so the visible label guides the victim while the actual click reaches the framed control.

![First click decoy alignment](img/first_click.png)
4. Align the decoy with the relevant button in the victim browser. For the multistep lab, keep the first and second decoys aligned with the two successive controls.

![Confirmation dialog after the first click](img/confirmation_dialog.png)

![Second click decoy alignment](img/second_click.png)
5. Deliver the stored exploit to the victim. The expected result is the lab-specific action described above.

![Multistep clickjacking exploit result](img/exploit_result.png)

## 4. Python Script

`exploit.py` accepts the authorized lab host. It discovers the exploit-server link from the lab landing page, stores the matching HTML payload, and requests delivery to the victim. The script uses only this lab's target path, parameters, iframe behavior, and decoy positioning.
