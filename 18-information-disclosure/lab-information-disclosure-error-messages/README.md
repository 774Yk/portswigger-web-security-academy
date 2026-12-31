# Information disclosure in error messages

## 1. Lab overview

Verbose error messages disclose the version of a vulnerable third-party framework.

## 2. Objective

Trigger an error, identify the framework version, and submit the version number.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

An invalid non-integer `productId` causes an error that reveals the framework version.

![Walkthrough screenshot 2](img/2.png)

Key procedure:

- Request `/product?productId=aaa` to trigger the verbose error.
- Read the disclosed framework version and submit it through the lab solution endpoint.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available. It was syntax-checked only and was not executed.
