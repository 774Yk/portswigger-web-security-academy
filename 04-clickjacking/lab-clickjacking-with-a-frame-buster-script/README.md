# Clickjacking with a frame buster script

## Lab Information
- Vulnerability section: Clickjacking
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/clickjacking/lab-frame-buster-script

## 1. Lab Objective

Bypass the client-side frame buster and clickjack the account email update action.

![Frame buster explanation](img/frame_buster_explanation.png)

## 2. Vulnerability Explanation

The client-side frame buster is neutralized by sandboxing the iframe without allowing scripts. The allow-forms permission preserves the form submission needed by the framed account page, and the email parameter prepopulates the target form.

## 3. Solution Walkthrough

1. Identify the target page and confirm that it can be framed in an authorized lab instance.

![Frame-buster lab account form](img/account_form.png)
2. Build the lab-specific HTML proof of concept. The included `clickjacking-lab-03.html` shows the iframe dimensions, opacity, stacking order, decoy text, and target action for this lab. The HTML uses sandbox=allow-forms and TARGET_HOST and ATTACKER_EMAIL placeholders.

![Frame buster blocking a framed page](img/prevented_frame.png)
3. Place the HTML in the exploit server response body. Keep the target iframe above the decoy so the visible label guides the victim while the actual click reaches the framed control.

![Frame-buster exploit result](img/exploit_result.png)
4. Align the decoy with the relevant button in the victim browser. For the multistep lab, keep the first and second decoys aligned with the two successive controls.
5. Deliver the stored exploit to the victim. The expected result is the lab-specific action described above.

## 4. Python Script

`exploit.py` accepts the authorized lab host. It discovers the exploit-server link from the lab landing page, stores the matching HTML payload, and requests delivery to the victim. The script uses only this lab's target path, parameters, iframe behavior, and decoy positioning.
