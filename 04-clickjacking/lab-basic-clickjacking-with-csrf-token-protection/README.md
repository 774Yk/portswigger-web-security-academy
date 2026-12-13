# Basic clickjacking with CSRF token protection

## Lab Information
- Vulnerability section: Clickjacking
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected

## 1. Lab Objective

Delete the victim account by placing a transparent account iframe beneath a decoy click target.

![Basic clickjacking lab description](img/lab_description.png)

## 2. Vulnerability Explanation

The account page can be framed, and its delete form includes a CSRF token. Clickjacking does not need to forge that token because the framed page loads in the victim session and submits its own token when the hidden control is clicked.

## 3. Solution Walkthrough

1. Identify the target page and confirm that it can be framed in an authorized lab instance.
2. Build the lab-specific HTML proof of concept. The included `clickjacking-lab-01.html` shows the iframe dimensions, opacity, stacking order, decoy text, and target action for this lab. The HTML uses TARGET_HOST as a placeholder for an authorized lab instance.
3. Place the HTML in the exploit server response body. Keep the target iframe above the decoy so the visible label guides the victim while the actual click reaches the framed control.

![Basic clickjacking exploit result](img/exploit_result.png)
4. Align the decoy with the relevant button in the victim browser. For the multistep lab, keep the first and second decoys aligned with the two successive controls.
5. Deliver the stored exploit to the victim. The expected result is the lab-specific action described above.

## 4. Python Script

`exploit.py` accepts the authorized lab host. It discovers the exploit-server link from the lab landing page, stores the matching HTML payload, and requests delivery to the victim. The script uses only this lab's target path, parameters, iframe behavior, and decoy positioning.
