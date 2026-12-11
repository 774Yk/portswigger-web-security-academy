# DOM XSS in jQuery selector sink using a hashchange event

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hashchange-event

## 1. Lab Objective

Use the client-side data flow described in the lab to trigger the required JavaScript behavior.

## 2. Vulnerability Explanation

A hashchange handler uses the URL fragment as a jQuery selector when it searches for a post to scroll into view. Crafted fragment content can alter the selector result and create an element with an event handler.

## 3. Solution Walkthrough

1. Inspect the homepage script and locate the handler that reacts to `hashchange` and passes the fragment to the jQuery selector function.

   ![Hashchange source](img/source.png)
2. Use a harmless fragment and observe the selector error for a title that does not exist.

   ![Selector error](img/error.png)
3. Prepare a page on the lab's exploit server that embeds the lab page and changes its fragment after the frame loads. Use an image with an invalid source and an `onerror` handler in the fragment, for example `<img src=x onerror=print()>`.

   ![Hashchange breakpoint](img/breakpoint.png)

   ![Injected image object](img/post.png)

   ![Alert result](img/alert.png)
4. Deliver the page to the victim so the fragment change invokes the vulnerable handler and the `print()` function runs.

   ![Success state](img/success.png)

## 4. Prevention

Keep untrusted data out of executable HTML and JavaScript contexts. Prefer text APIs for text, validate URL schemes before assigning links, and use context-aware output encoding where markup is required.

## 5. Python Script

`exploit.py` retrieves the exploit-server address, publishes a lab-specific iframe payload, and delivers it to the victim. It accepts the lab URL as its only command-line argument.
