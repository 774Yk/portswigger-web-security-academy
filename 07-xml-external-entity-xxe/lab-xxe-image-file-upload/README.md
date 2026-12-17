# Exploiting XXE via image file upload

## Lab Information
- Vulnerability section: XML external entity (XXE) injection
- Difficulty: Practitioner

## 1. Lab Objective

Upload an SVG avatar that causes the image processor to display the contents of `/etc/hostname`.

## 2. Vulnerability Explanation

The avatar pipeline processes SVG as XML. If external entities remain enabled, an uploaded SVG can define a file-backed entity and render its value as text in the image.

## 3. Solution Walkthrough

1. Open the comment form and identify the avatar upload field.

   ![Comment and avatar upload](img/1.png)

2. Inspect the multipart upload and change the avatar filename to `test.svg` with content type `image/svg+xml`.

   ![Avatar upload request](img/2.png)

The following image shows the multipart avatar data that is sent with the upload request.

   ![Multipart avatar data](img/3.png)

3. Use an SVG document with an external entity for `/etc/hostname`:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/hostname"> ]>
   <svg xmlns="http://www.w3.org/2000/svg" width="300" height="200">
     <text font-size="16" x="0" y="16">&xxe;</text>
   </svg>
   ```

   ![SVG XXE payload](img/4.png)

4. The server processes the upload and the comment is created with the rendered avatar.

   ![Processed avatar response](img/5.png)

The next screenshot shows the response after the server processes the uploaded SVG.

   ![Comment response](img/6.png)

5. View the comment and read the hostname rendered in the uploaded image.

   ![Hostname rendered in the avatar](img/7.png)

The submitted comment and its rendered avatar are shown in the next image.

   ![Submitted comment result](img/8.png)

## 4. Python Script

`exploit.py` writes the lab-specific SVG payload to a local file. It accepts an optional `--output` path, defaulting to `xxe-avatar.svg`, and an optional `--file` path, defaulting to `/etc/hostname`. It does not upload the file or contact a lab host.

## Supporting Files

- `exploit.py` generates the SVG avatar payload.
- `img/` contains the walkthrough screenshots embedded above.
