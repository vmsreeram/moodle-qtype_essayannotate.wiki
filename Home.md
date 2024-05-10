# Essay annotate question type
The essay annotate question type is an extension to [essay question type](https://docs.moodle.org/404/en/Essay_question_type) that allows the teacher to annotate the files uploaded as attachments by the student in an answer. The file types supported include PDF and those with mime type **image or text** such as .png, .jpeg, .py, .c, .cpp, and .txt.

Moodle versions 4.0 and later are supported.

## Settings page 
After the installation of the plugin, the admin user will be prompted to enter ImageMagick Path and Ghostscript Path. Please ensure that these are valid paths.
<div align = "center">
<table><tr><td>
<img width="550" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/7832fb6c-e359-4ea6-b774-0c1258e9f389">
</td></tr></table>
</div>

## Adding an essay annotate question
Choose the question type to be `Essay annotate` when you want to add a question either to a question bank or a quiz.
<div align = "center">
<table><tr><td>
<img width="450" alt="Adding an essay annotate question" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/8bcd7325-52cf-4c15-bc27-81c5d062d47e">

</td></tr></table>
</div>

## Reaching the annotator interface
When a teacher reviews a quiz attempt by a student and clicks on `Make comment or override mark` for a question attempt, the teacher is taken to the grading page in a popup (URL ends with comment.php) where the `Annotate` buttons are visible adjacent to each file uploaded by the student.
<div align = "center">
<table><tr><td>
<img src = "https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/5dbfc3f9-ad63-43a2-9a44-b3fbac2c0154" width=722 height=auto>
</td></tr></table>
</div>

On clicking the `Annotate` button, the teacher is taken to the annotator interface.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/e1c714b9-a951-4cfe-ad73-a5e284f9dd92" width=722 height=auto>
</td></tr></table>
</div>

The tools available in the interface to annotate are the following.

**1. Stroke and fill color** 
<img width="80" height=auto alt="Stroke and fill colors" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/94fa4775-3bdf-43d8-af9c-5a3d98251550">: The stroke and fill color can be selected from a list of colors present in the UI. These are supported for all the options described below.

**2. Freehand drawing** <img width="25" height=auto alt="Freehand drawing tool" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/74871fe8-59f3-435d-865d-b0e3167ed892">: This option allows for drawing and writing over the PDF. This
could be possibly used for some circling of mistakes or providing feedback in the form of short sentences written by hand. The color of the brush can be selected from a list of colors, however thickness of the brush can not be changed. The drawing can be translated into different parts of the file. 

**3. Text box** 
<img width="25" height=auto alt="Text box tool" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/f0ae352a-587b-4ace-917b-9226d6e32603">: There is a text box using which we can add texts over the file, possible to provide a small paragraph of typed-in text as feedback to the student. The font size and color can be changed.

**4. Highlight box** <img width="25" height=auto alt="Highlight box tool" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/474f3a86-f76f-424a-aec6-1dfd8c80a295">: The highlight box can be used to highlight any part of the file, possibly to highlight a mistake made by the student. The highlight box is in fact a translucent rectangle. It can be scaled and translated. The fill color of the highlight box can be changed.


**5. Select and delete** 
<img width="25" height=auto alt="Select tool" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/f8a84b2c-1db1-470c-8dc2-7a4518f27229"> <img width="25" height=auto alt="Delete tool" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/f15913b4-9c08-4fd5-b19e-5a6a5ce0bc87">: The user can select an annotation object already added **in this session** using the select tool. This object can then be translated. Delete option is used to delete the currently selected annotation object.


Once the annotation is done, the teacher can press the <img width="75" height=auto alt="Save and Exit" src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/73331451/c7582c39-3e54-4f1b-a366-68c496835c17"> button on the right side of the toolbar to save the annotated file and exit from the interface. Once the file is saved, it will be shown under **Corrected Documents** in the question attempt. Also, a default comment, "Teacher has started grading", will be given, provided the teacher did not give any comment to the question attempt prior to annotation. 

## View after annotation

### Teacher's view

In the image below, it can be seen that after annotating dbms_report.pdf, it is being shown under the **Corrected Documents** section, and the default comment is also given.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/a1850ee7-abd5-4e86-838e-7bae070b9f29" width=722 height=auto>
</td></tr></table>
</div>

After each annotation is saved, two steps are added to the question attempt. The first step contains the file that was annotated along with the time of annotation and user who performed the annotation. The second step contains the comment made by the teacher. Since the teacher did had not given any comment earlier, the default comment can be seen. The image below shows the Response History table after the annotation of dbms_report.pdf.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/6afc5de6-494f-4762-966e-700ca3d2f7df" width=722 height=auto>
</td></tr></table>
</div>

### Student's view
Once a file is annotated, the student can only see the comment made by teacher (or the default comment) until the question attempt is graded.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/2d046c80-182d-43e2-a1bb-ebea43d22d9a" width=722 height=auto>
</td></tr></table>
</div>

Once teacher has graded the question attempt, the student will be able to see all the annotated files and comment given by the teacher. In the Corrected Documents section, for image and text files, since they are converted to PDF for annotation, `_topdf` is appended to their file name and extension is also updated to .pdf.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/b3cd1b27-7e7b-493a-b1a3-27d340b2bc13" width=722 height=auto>
</td></tr></table>
</div>

## Behaviour for unsupported files
The only supported files are PDF, image, or text files. Any other types of files are not supported. When the teacher tries to annotate an unsupported file the below error is shown. 
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/16db70be-dd69-42ab-97b7-5fecaec07e58" width=600 height=auto>
</td></tr></table>
</div>

## Incorrect dependency path or permissions
If teacher is trying to annotate an image or text file but the path to ImageMagick (set by the admin user) is not correct or the lack of write permission of `moodledata/temp/essayPDF` directory, the below error is shown.
<div align="center">
<table><tr><td>
    <img src="https://github.com/vmsreeram/moodle-qtype_essayannotate/assets/75631297/34bc5423-5a91-43f0-8819-29e9c5acb017" width=600 height=auto>
</td></tr></table>
</div>

For PDF with version > 1.4, Ghostscript is used to convert it down to 1.4 because a dependency of annotator supports only upto PDF version 1.4. When the teacher is trying to annotate a PDF file with version > 1.4 but there is some issue with Ghostscript path, clicking `Save and Exit` button after annotation will show `Not able to save the file`.
