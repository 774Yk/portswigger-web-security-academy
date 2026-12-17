# Blind SSRF with out-of-band detection

## 1. Lab Overview

The application uses analytics software that fetches the URL in a page's `Referer` header. The response from that server-side request is not displayed in the application. The objective is to cause an out-of-band HTTP request to a Burp Collaborator domain.

## 2. Objective

Place a Collaborator URL in the `Referer` header of a product request and confirm the resulting DNS or HTTP interaction in Burp Collaborator.

## 3. Walkthrough

### Identify the request

Open a product page and send its request to Repeater. The request contains a `Referer` header that the analytics component processes.

![Product request with a Referer header](img/request.png)

### Trigger the out-of-band request

Replace the `Referer` value with a Collaborator payload generated for the current Burp session, then send the modified request.

![Modified Referer request](img/modified_request.png)

The Collaborator client receives traffic from the lab server, confirming that the server fetched the supplied URL.

![Collaborator traffic](img/collaborator_traffic.png)

![Lab success confirmation](img/success.png)

## 4. Supporting Files

This lab uses Burp Repeater and Burp Collaborator interactively; no standalone implementation file is included.
