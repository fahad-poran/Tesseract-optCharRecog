# Tesseract OCR — NID Extraction README
> Optical Character Recognition
> Detailed guide for integrating Tesseract (charlesw .NET wrapper) into an ASP.NET MVC 5 application to extract NID information (Bangla name, English name, DOB, NID number), plus wiring the partial view + main `CreateEmployee` page.

![Introduction Screenshot](images/intro.png)
---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Folder structure / files to add](#folder-structure--files-to-add)
- [Install Tesseract (NuGet) and tessdata](#install-tesseract-nuget-and-tessdata)
- [Controller: UploadNid (AJAX-friendly)](#controller-uploadnid-ajax-friendly)
- [OCR Helper functions (recommended)](#ocr-helper-functions-recommended)
  - [Full-image OCR + keyword extraction (fallback)](#full-image-ocr--keyword-extraction-fallback)
  - [Optional ROI crop function (if you need better accuracy)](#optional-roi-crop-function-if-you-need-better-accuracy)
- [Partial view integration](#partial-view-integration)
- [View (JS) — upload, preview, AJAX, populate partial fields, apply to main form](#view-js----upload-preview-ajax-populate-partial-fields-apply-to-main-form)
- [Mapping partial -> CreateEmployee main form (apply data)](#mapping-partial---createemployee-main-form-apply-data)
- [Save endpoint (server-side) example](#save-endpoint-server-side-example)
- [Common errors & fixes](#common-errors--fixes)
- [Accuracy improvement tips](#accuracy-improvement-tips)
- [Security & performance considerations](#security--performance-considerations)
- [Testing & Debugging checklist](#testing--debugging-checklist)
- [References & links](#references--links)

---

## Overview

This README documents a complete, practical approach to extract the **Bangla name** (preferred), **English name**, **Date of birth**, and **NID number** from a photo of a Bangladeshi NID using the `charlesw/tesseract` .NET wrapper. The flow used in your project:

1. Upload image in a partial view (modal)
2. Send image to `/Employee/UploadNid` by AJAX
3. Backend runs Tesseract OCR (`ben+eng`) and applies simple extraction logic
4. Server responds with JSON `{ success:true, extractedData: { BanName, EngName, DateOfBirth, NID } }`
5. Partial view populates its fields; user verifies/corrects
6. On Save, partial view sends the values to the main `CreateEmployee` form fields (client-side mapping)

This document includes code that mirrors your MVC 5 patterns and the JavaScript you already use.

---

## Prerequisites

- Visual Studio (2017/2019/2022) or similar
- ASP.NET MVC 5 project (full .NET Framework)
- NuGet package: `Tesseract` (charlesw .NET wrapper)
- jQuery (the view uses jQuery for AJAX and UI)
- `tessdata` language files (eg. `ben.traineddata` and `eng.traineddata`)

---


![Introduction Screenshot](images/intro2.png)

## Folder structure / files to add

Place these in your project:

```
YourProject/
  ├─ Controllers/EmployeeController.cs
  ├─ Views/Employee/CreateEmployee.cshtml
  ├─ Views/Employee/_ExtractedNidPartial.cshtml  <-- partial view (modal)
  ├─ Uploads/   <-- server-side uploaded images (ensure write permission)
  ├─ tessdata/  <-- add eng.traineddata and ben.traineddata here
  └─ packages.config / packages restored
```

**Important:** ensure `eng.traineddata` and `ben.traineddata` are present and have `Copy to Output Directory = Copy if newer` in file properties so they arrive in `bin/tessdata/` after build.

---

![Introduction Screenshot](images/intro3.png)

## Install Tesseract (NuGet) and tessdata

1. NuGet: `Install-Package Tesseract`
2. Download tessdata files (eng, ben) from the official `tessdata` repository (or Tesseract project releases) and drop them into `~/tessdata/` in your project.
3. Set each `.traineddata` file property **Copy to Output Directory** → `Copy if newer`.

**Engine initialization:** use `new TesseractEngine(Server.MapPath("~/tessdata"), "ben+eng", EngineMode.Default)` so both Bengali and English are available.

---

## Controller: UploadNid (AJAX-friendly)

Below is a sample `UploadNid` controller action that accepts the posted file, saves it, runs an OCR helper, and returns JSON the frontend expects.

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using System.Web;
using System.Web.Mvc;

public class EmployeeController : Controller
{
    [HttpPost]
    public async Task<ActionResult> UploadNid(HttpPostedFileBase nidImage)
    {
        if (nidImage == null || nidImage.ContentLength == 0)
            return Json(new { success = false, message = "No file uploaded" });

        try
        {
            var fileName = Path.GetFileName(nidImage.FileName);
            var uploadsDir = Server.MapPath("~/Uploads");
            if (!Directory.Exists(uploadsDir)) Directory.CreateDirectory(uploadsDir);

            var savedPath = Path.Combine(uploadsDir, fileName);
            nidImage.SaveAs(savedPath);

            // tessDataPath
            string tessDataPath = Server.MapPath("~/tessdata");

            // Call helper to extract fields
            var extractor = new NidExtractor(tessDataPath);
            var result = extractor.ExtractFields(savedPath); // returns tuple (BanglaName, EngName, DOB, NID)

            var responseData = new {
                BanName = result.BanglaName?.Trim(),
                EngName = result.EnglishName?.Trim(),
                DateOfBirth = result.DateOfBirth?.Trim(),
                NID = result.NidNumber?.Trim()
            };

            return Json(new { success = true, extractedData = responseData });
        }
        catch (Exception ex)
        {
            // log ex
            return Json(new { success = false, message = "Error processing image: " + ex.Message });
        }
    }

    [HttpPost]
    public ActionResult SaveNidData(string banName, string engName, string dateOfBirth, string nidNumber)
    {
        // TODO: Map to your HR model, validations and save to DB
        // Example: var emp = new HrEmployee { FullName = engName, BanglaName = banName, DOB = parsedDate, NID = nidNumber };

        return Json(new { success = true });
    }

    public async Task<ActionResult> CreateEmployee()
    {
        if (Session["UserID"] != null)
        {
            ViewBag.UserId = Session["UserID"].ToString();
            var BuId = Convert.ToInt64(Session["BusinessUnitId"]);

            var maxId = db.HrEmployees.Max(m => m.IdCardNo);
            var lastId = await db.HrEmployees.Where(w => w.IdCardNo == maxId && w.BusinessUnitId == BuId).FirstOrDefaultAsync();
            Int64 thisId = 1;

            if (maxId != null)
            {
                thisId = Convert.ToInt64(lastId.IdCardNo) + 1;
            }

            ViewBag.IdCard = "";
            ViewBag.Title = "Create Employee";
            return View();
        }
        else
        {
            return RedirectToAction("Login", "Login", new { area = "" });
        }
    }
}
```

> **Note:** Replace `db` usage with your actual EF context reference.

---

## OCR Helper functions (recommended)

You already experimented with several helper variants during development. Below are two recommended helpers:

### Full-image OCR + keyword extraction (fallback)

This approach performs OCR on the entire image (with `ben+eng`) and then searches the OCR'd text for keywords like `"নাম"` or `"Name"`. It's robust against small misalignment but relies on OCR to capture the keyword. Good first attempt.

```csharp
using Tesseract;
using System.Linq;

public class NidExtractor
{
    private readonly string tessDataPath;
    public NidExtractor(string tessDataPath)
    {
        this.tessDataPath = tessDataPath;
    }

    public (string BanglaName, string EnglishName, string DateOfBirth, string NidNumber) ExtractFields(string imagePath)
    {
        string banName = string.Empty;
        string engName = string.Empty;
        string dob = string.Empty;
        string nid = string.Empty;

        using (var engine = new TesseractEngine(tessDataPath, "ben+eng", EngineMode.Default))
        using (var pix = Pix.LoadFromFile(imagePath))
        using (var page = engine.Process(pix))
        {
            var fullText = page.GetText();
            var lines = fullText.Split(new[] { '\n', '\r' }, StringSplitOptions.RemoveEmptyEntries)
                                .Select(l => l.Trim())
                                .Where(l => !string.IsNullOrWhiteSpace(l)).ToArray();

            for (int i = 0; i < lines.Length; i++)
            {
                var line = lines[i];
                if (line.StartsWith("নাম") || line.StartsWith("Name", StringComparison.OrdinalIgnoreCase))
                {
                    // Try inline value after colon
                    var parts = line.Split(new[] { ':', '-' }, 2);
                    if (parts.Length > 1 && !string.IsNullOrWhiteSpace(parts[1]))
                    {
                        // choose bangla or english based on presence of Bangla characters
                        if (ContainsBangla(parts[1])) banName = parts[1].Trim();
                        else engName = parts[1].Trim();
                    }
                    else if (i + 1 < lines.Length)
                    {
                        // next line likely contains name
                        var next = lines[i + 1];
                        if (ContainsBangla(next)) banName = next;
                        else engName = next;
                    }
                }

                // DOB detection (try simple digit / month patterns)
                if (dob == string.Empty && (line.ToLower().Contains("dob") || line.Contains("Born") || line.Any(char.IsDigit)))
                {
                    // Basic heuristics: look for date-like tokens
                    if (TryFindDateInText(line, out string foundDate)) dob = foundDate;
                }

                // NID detection: often a long numeric token
                if (nid == string.Empty)
                {
                    var digits = new string(line.Where(c => char.IsDigit(c)).ToArray());
                    if (digits.Length >= 8) // heuristic
                    {
                        nid = digits;
                    }
                }
            }
        }

        return (banName, engName, dob, nid);
    }

    private bool ContainsBangla(string s)
    {
        return s.Any(c => c >= '\u0980' && c <= '\u09FF');
    }

    private bool TryFindDateInText(string text, out string parsed)
    {
        parsed = null;
        // Keep this simple: search for dd MMM yyyy or dd/mm/yyyy style patterns using regex
        var m = System.Text.RegularExpressions.Regex.Match(text, "(\\d{1,2}[/\\-]\\d{1,2}[/\\-]\\d{2,4})");
        if (m.Success) { parsed = m.Value; return true; }
        var m2 = System.Text.RegularExpressions.Regex.Match(text, "(\\d{1,2}\\s+[A-Za-z]{3,}\\s+\\d{4})");
        if (m2.Success) { parsed = m2.Value; return true; }
        return false;
    }
}
```

This helper uses heuristics — it’s not perfect but often enough for NID where the layout is somewhat consistent and the words "নাম" / "Name" exist.

---

### Optional ROI crop function (if you need better accuracy)

If photos are taken in a consistent manner (phone camera with similar placement) then cropping a region of interest (ROI) that contains the Name line dramatically increases accuracy. Example helper that crops and runs OCR on the crop only:

```csharp
public static string ExtractNameFromNidByCrop(string imagePath, string tessDataPath, Rectangle cropRect)
{
    var tempCrop = Path.Combine(Path.GetDirectoryName(imagePath), "nid_name_crop.png");
    using (var original = new Bitmap(imagePath))
    {
        using (var cropped = new Bitmap(cropRect.Width, cropRect.Height))
        using (var g = Graphics.FromImage(cropped))
        {
            g.DrawImage(original, new Rectangle(0,0,cropped.Width,cropped.Height), cropRect, GraphicsUnit.Pixel);
            cropped.Save(tempCrop, System.Drawing.Imaging.ImageFormat.Png);
        }
    }

    using (var engine = new TesseractEngine(tessDataPath, "ben+eng", EngineMode.Default))
    using (var pix = Pix.LoadFromFile(tempCrop))
    using (var page = engine.Process(pix))
    {
        return page.GetText().Trim();
    }
}
```

**Note:** If you use crop, store debug crops to disk (as shown above) and visually inspect them during calibration.

---

## Partial view integration

Create a partial view in `Views/Employee/_ExtractedNidPartial.cshtml`. Put the modal and the extracted-data form inside. Render this partial in `CreateEmployee.cshtml` using:

```cshtml
@Html.Partial("_ExtractedNidPartial")
```

Or if your `CreateEmployee` is strongly-typed and you want to pass a model:

```cshtml
@Html.Partial("_ExtractedNidPartial", Model)
```

**Important:** The partial runs in the same DOM, so JavaScript in the partial can directly access and set main form fields like `#FullName`, `#BanglaName`, etc.

---

## View (JS) — upload, preview, AJAX, populate partial fields, apply to main form

You already have a working pattern. Summarized essential parts:

1. Preview image client-side with `FileReader`.
2. On `Upload for OCR Processing` create `FormData` and POST to `/Employee/UploadNid`.
3. On success, populate partial inputs and show the modal/section.
4. `Verify / Correct All` enables fields for editing.
5. `Save` collects the partial inputs and copies them into the main CreateEmployee inputs.

### Example: gather partial fields and call `saveInformation(data)`

```js
$('#saveBtn').on('click', function() {
    var data = {
        banName: $('#banName').val().trim(),
        engName: $('#engName').val().trim(),
        dateOfBirth: $('#dateOfBirth').val().trim(),
        nidNumber: $('#nidNumber').val().trim()
    };

    saveInformation(data);
});

function saveInformation(data) {
    if (data.engName && data.engName !== 'Not found') {
        $('#FullName').val(data.engName);
    }
    if (data.banName && data.banName !== 'Not found') {
        $('#BanglaName').val(data.banName);
    }
    if (data.dateOfBirth && data.dateOfBirth !== 'Not found') {
        $('#DateOfBirth').val(data.dateOfBirth);
    }
    if (data.nidNumber && data.nidNumber !== 'Not found') {
        $('#NidNumber').val(data.nidNumber);
    }

    // Optionally close modal and show success
    $('#verifyModal').hide();
}
```

This mirrors your existing approach and keeps the code minimal.

---

## Save endpoint (server-side) example

A typical `SaveNidData` endpoint (already shown earlier) receives `banName`, `engName`, `dateOfBirth`, `nidNumber` and persists to DB. Add server-side validation (eg. ensure at least one name present, date is parsable):

```csharp
[HttpPost]
public ActionResult SaveNidData(string banName, string engName, string dateOfBirth, string nidNumber)
{
    if (string.IsNullOrWhiteSpace(engName) && string.IsNullOrWhiteSpace(banName))
        return Json(new { success = false, message = "At least one name is required" });

    DateTime parsedDob = DateTime.MinValue;
    if (!string.IsNullOrWhiteSpace(dateOfBirth)) DateTime.TryParse(dateOfBirth, out parsedDob);

    // Save to DB (map to your entity)

    return Json(new { success = true });
}
```

---

## Common errors & fixes

### `Tesseract.TesseractException: Failed to initialise tesseract engine.`
- Ensure `tessdata` folder exists in the *output/bin* folder and contains `eng.traineddata` and `ben.traineddata`.
- Use `Server.MapPath("~/tessdata")` to get correct physical path.
- Ensure files are not corrupted and are named exactly `ben.traineddata` / `eng.traineddata`.

### `CS0104 'ImageFormat' is an ambiguous reference` (compiler error)
- Use fully-qualified name:
  ```csharp
  System.Drawing.Imaging.ImageFormat.Png
  ```
- Or add alias at top:
  ```csharp
  using DrawingImageFormat = System.Drawing.Imaging.ImageFormat;
  ```

### OCR returns empty for cropped area
- Check the saved crop image (save debug crop files) to ensure you actually captured the textual area.
- Increase crop size while calibrating.
- Improve image preprocessing (grayscale, thresholding) prior to OCR.

---

## Accuracy improvement tips

- Use the `ben+eng` language argument: `new TesseractEngine(tessDataPath, "ben+eng", EngineMode.Default)`.
- Preprocess images:
  - Convert to grayscale.
  - Resize to increase effective DPI (e.g. scale up to ~300 DPI equivalent).
  - Apply adaptive thresholding / contrast stretching.
  - Apply denoising when images are noisy.

- Use ROI cropping where possible (consistent camera positions) — crops drastically reduce noise.
- If recognition for Bangla is poor, try cloud OCR (Google Vision, Azure OCR, AWS Textract) as a fallback — these services often provide better language support.

---

## Security & performance considerations

- Validate uploaded file types and size server-side (e.g., limit to 4–8 MB).
- Store uploads outside of webroot or protect the Uploads folder.
- Run OCR asynchronously (if processing large volumes) and return status updates to the client.
- Cache traineddata and reuse the `TesseractEngine` instance when appropriate (but be mindful of thread-safety; creating and disposing for each file is simplest).

---

## Testing & Debugging checklist

1. Build project and ensure `bin/tessdata/eng.traineddata` and `ben.traineddata` exist.
2. Upload a clear NID photo; check server-side saved image in `Uploads/`.
3. Check debug crops (if you enabled them) to confirm crop region.
4. Log `page.GetText()` raw output and inspect for keywords `নাম` / `Name`.
5. If initial OCR is poor, try image preprocessing and re-run.

---

## References & links

- `Tesseract .NET wrapper (charlesw)` — https://github.com/charlesw/tesseract
- `Tesseract tessdata repository` — https://github.com/tesseract-ocr/tessdata
- `Tesseract documentation` — https://tesseract-ocr.github.io/
- `Google Vision OCR` — https://cloud.google.com/vision/docs/ocr
- `Azure Cognitive Services: OCR` — https://learn.microsoft.com/azure/cognitive-services/computer-vision/


---

### Final Notes

- This README is intentionally practical: it wires to the exact flow you used (MVC5 + partial view modal + AJAX). Keep the modular helpers so you can swap OCR logic (Tesseract ↔ Cloud OCR) without touching the UI.
- If you want, I can also:
  - Provide a ready-to-drop `_ExtractedNidPartial.cshtml` file based on your last working view,
  - Convert the helper into an `async` Task-based pattern,
  - Add an optional pipeline to call Google Vision automatically when Tesseract confidence is low.

Happy coding — tweak the heuristics and crop calibration for the best results with your specific image set.

