# Exploiting XInclude to retrieve files

## Lab Information
- Vulnerability section: XML external entity (XXE) injection
- Difficulty: Practitioner

## 1. Lab Objective

Inject an XInclude directive into the product value to retrieve `/etc/passwd` when the application embeds that value inside a server-side XML document.

## 2. Vulnerability Explanation

The client controls only a value inside a larger XML document, so a complete `DOCTYPE` declaration is unavailable. XInclude can still include a local file from within the controlled value. The `parse="text"` attribute is needed because `/etc/passwd` is not XML.

## 3. Solution Walkthrough

1. Intercept the stock-check request and identify the controllable `productId` value.

   ![Stock-check request](img/1.png)

2. Set the value to an XInclude element:

   ```xml
   <foo xmlns:xi="http://www.w3.org/2001/XInclude">
   <xi:include parse="text" href="file:///etc/passwd"/>
   </foo>
   ```

   ![XInclude payload](img/2.png)

3. Send the request and inspect the returned value for the contents of `/etc/passwd`.

   ![Retrieved file response](img/3.png)

## 4. Python Script

`exploit.py` prints the lab-specific XInclude value. It accepts an optional `--file` argument, defaulting to `/etc/passwd`, and an optional `--element` argument for the surrounding XML element. The script only formats the injected value.

## Supporting Files

- `exploit.py` builds the XInclude file-retrieval payload.
- `img/` contains the walkthrough screenshots embedded above.
