## Reaching the annotator interface
When teacher reviews a quiz attempt by student and clicks on **Make comment or override mark** of a question attempt, teacher is taken to comment.php where the annotate buttons are visible adjacent to each file uploaded by student.
<div align = "center">
<table><tr><td>
<img src = "https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/5dbfc3f9-ad63-43a2-9a44-b3fbac2c0154" height=446 width=722>
</td></tr></table>
</div>

On clicking the annotate button teacher is taken to the annotator interface.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/e1c714b9-a951-4cfe-ad73-a5e284f9dd92" height=775 width=686>
</td></tr></table>
</div>

The various tools available in interface to annotate are the following - 

**1. Freehand drawing** - This option allows for drawing and writing over the PDF. This
could be possibly used for some circling of mistakes or providing feedback in the form
of short sentences written by hand. The color of the brush can be selected from a
list of colors. The drawing can be translated into different parts of the PDF. 

**2. Highlight box**- The highlight box can be used to highlight any part of the
PDF document, possibly to highlight a mistake made by the student. The highlight
box is in fact a transparent rectangle. It can be scaled and translated. The fill color
of the highlight box can be changed.

**3. Text box** - There is a text box using which we can add texts over
the PDF, possible to provide a small paragraph of typed-in text as feedback to the
student. The font size and color can be changed using the options present in the UI.

**4. Stroke and fill color** - The stroke and fill color can be selected from
a list of colors present in the UI. These are supported for all the options described
above.

**5. Select and delete** - The user can select an annotation object already added using the select tool. This object can then be translated. Delete option can be used to delete the currently selected annotation object


Once the annotation is done, teacher can press the **Save and Exit** button to save the annotated file. Once the file is saved it will be shown under corrected documents in the question attempt. Also a default comment of Teacher has started grading is also added. 

## View after annotation

### Teacher view

In the below image it can be seen that after annotating dbms_report.pdf it is being shown under corrected documents and also the default comment is added.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/a1850ee7-abd5-4e86-838e-7bae070b9f29" height=446 width=722>
</td></tr></table>
</div>

After each annotation is saved two steps are added to the question attempt. First step contains the file that was annotated along with the user and time of annotation. Second step contains the comment made by teacher, if no comment was made then the default comment will be added. The below shows the Response History table after annotation of dbms_report.pdf.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/6afc5de6-494f-4762-966e-700ca3d2f7df" height=446 width=722>
</td></tr></table>
</div>

### Student view
Once a file is annotated student can only see the default comment or comment made by teacher until the question attempt is graded.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/2d046c80-182d-43e2-a1bb-ebea43d22d9a" height=446 width=722>
</td></tr></table>
</div>

Once teacher has given grade to the question attempt student will be able to see all the annotated files and comment made by teacher. For files with mime type image or text, since they are converted to PDF files for annotation, _topdf is appended to their file name and extension is also changed to .pdf.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/d73e6b2a-414a-480a-8483-dfbb212b2787" height=446 width=722>
</td></tr></table>
</div>

## Behaviour for unsupported files
PDF files and files with mime type as image or text are considered for annotation. Files with other mime types and files having supported mime types but having mismatch between mime type and file extension are not supported. When teacher tries to annotate an unsupported file the below error is shown - 
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/16db70be-dd69-42ab-97b7-5fecaec07e58" height=370 width=600>
</td></tr></table>
</div>

## Incorrect dependency path and permissions
If teacher is trying to annotate a file with mime type image or text and the path to ImageMagick is not correct or there is some issue with permission of essayPDF directory present in temp directory of moodledata the below error is shown.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/34bc5423-5a91-43f0-8819-29e9c5acb017" height=370 width=600>
</td></tr></table>
</div>

For PDF with version > 1.4, Ghostscript is used to convert it to 1.4 as FPDF-FPDI supports only upto PDF version 1.4. When teacher is trying to annotate a PDF file with version > 1.4 and there is some issue with Ghostscript path, clicking Save and Exit button after annotation will show **Not able to save the file**.
