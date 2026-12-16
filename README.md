<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Common Syllabus Errors</title>
  <style>
    body {
      font-family: "Segoe UI", -apple-system, BlinkMacSystemFont, Roboto, sans-serif;
      color: #323130;
      max-width: 900px;
      margin: 40px auto;
      padding: 0 20px;
      line-height: 1.5;
    }


    h1 {
      font-size: 24px;
      font-weight: 600;
      margin-bottom: 24px;
    }


    a {
      color: #0078d4;
      text-decoration: underline;
    }


    a:hover {
      color: #106ebe;
    }


    summary {
      list-style: none;
      cursor: pointer;
      user-select: none;
      display: flex;
      align-items: center;
    }
    summary::-webkit-details-marker {
      display: none;
    }


    /* Main Categories */
    .category-group {
      margin-bottom: 12px;
    }


    .category-header {
      font-size: 19px;
      font-weight: 500;
      padding: 10px 8px;
    }


    .chevron {
      display: inline-block;
      width: 7px;
      height: 7px;
      border-right: 1.5px solid #605e5c;
      border-bottom: 1.5px solid #605e5c;
      transform: rotate(-45deg);
      margin-right: 14px;
      transition: transform 0.15s ease;
      flex-shrink: 0;
    }


    details[open] > summary .chevron {
      transform: rotate(45deg);
    }


    /* Sub-Item Accordions */
    .sub-item {
      border-bottom: 1px solid #edebe9;
      margin-left: 18px;
    }


    .sub-header {
      font-size: 15px;
      font-weight: 500;
      padding: 12px 8px;
    }


    .sub-header:hover,
    .category-header:hover {
      background-color: #f3f2f1;
    }


    /* Expanded Content */
    .sub-content {
      padding: 8px 16px 20px 30px;
      font-size: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }


    .sub-content h4 {
      font-size: 15px;
      font-weight: 600;
      margin: 8px 0 2px 0;
      color: #201f1e;
    }


    .sub-content p,
    .sub-content ol,
    .sub-content ul {
      margin: 0;
    }


    .sub-content ol,
    .sub-content ul {
      padding-left: 22px;
    }


    .sub-content li {
      margin-bottom: 4px;
    }


    .sub-content img {
      max-width: 650px;
      width: 100%;
      height: auto;
      border: 1px solid #edebe9;
      border-radius: 4px;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      margin-top: 4px;
    }
  </style>
</head>
<body>


  <h1>Common Syllabus Errors</h1>


  <!-- ==================== 1. USING SIMPLE ==================== -->
  <details class="category-group" open>
    <summary class="category-header">
      <span class="chevron"></span>
      Using Simple
    </summary>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        How to Reset a Component
      </summary>
      <div class="sub-content">
        <ol>
          <li>Select the "Reset" button. 
<br /> 
<img src="images/reset-step1.png" alt="Reset button location" /></li>
          <li>Select the checkbox for the component you wish to reset.
<br />
    <img src="images/reset-step2.png" alt="Component checkbox selected" /></li>
          <li>Select the “Next” button.
<br />
    <img src="images/reset-step3.png" alt="Next button selected" /></li>
          <li>Select the “Reset” button.
<br />
    <img src="images/reset-step4.png" alt="Reset button selected" /></li>
          <li>Select the “Close” button.
<br />
    <img src="images/reset-step5.png" alt="Close button selected" /></li>
          <li>Verify your changes.</li>
        </ol>
        <!-- Optional image: remove if not needed -->
        <img src="images/reset-component.png" alt="Resetting a component in Simple Syllabus" />
      </div>
    </details>
  </details>


  <!-- ==================== 2. ACCESSIBILITY AND FORMATTING ==================== -->
  <details class="category-group" open>
    <summary class="category-header">
      <span class="chevron"></span>
      Accessibility and Formatting
    </summary>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Accessibility
      </summary>
      <div class="sub-content">
        <p>Texas A&amp;M University is committed to providing equitable access to learning opportunities for all students. This includes access to electronic and information resources. Faculty members are responsible for ensuring their electronic syllabus meets accessible document standards. (See <a href="https://rules-saps.tamu.edu/PDFs/29.01.04.M0.02.pdf" target="_blank" rel="noopener">TAMU SAP 29.01.04.M0.02</a>.)</p>
        <p>Use the Accessibility Checker in Simple Syllabus to confirm there are no remaining issues before you submit your syllabus.</p>


        <h4>The most common issues are listed below:</h4>


        <h4>Heading Structure</h4>
        <ul>
          <li>Structure syllabus content in a hierarchical manner by using headings. Do not simply change the font size and style. Instead, use the “heading style” feature of your word processor to add headings to your document (c.f., “<a href="https://support.office.com/en-us/article/add-a-heading-3eb8b917-56dc-4a17-891a-a026b2c790f2" target="_blank" rel="noopener">Add a Heading</a>,” Microsoft Office Support website).</li>
          <li>Use “Heading 1” as the page title or the main content heading. In general, you should only have a single “Heading 1” in a document.</li>
          <li>Use “Heading 2” as a major section heading. Use “Heading 3” as a sub heading within “Heading 2” and so on for each subsequent sub level.</li>
          <li>Do not skip heading levels. You should not go from “Heading 3” to “Heading 5.”</li>
        </ul>


        <h4>Alternative Text for Images</h4>
        <ul>
          <li>Add alternative text for all images contained in the syllabus document.</li>
          <li>Use a succinct, accurate, and equivalent description of the image content or function.</li>
        </ul>


        <h4>Hyperlinks</h4>
        <ul>
          <li>Add descriptive link text that does not rely on the surrounding text.</li>
          <li>Keep the number of words in the link text to a minimum.</li>
          <li>Display the hyperlink as underlined text that stands out from the surrounding text.</li>
          <li>Avoid using link text that is ambiguous or dependent upon context (e.g., “click here”).</li>
        </ul>


        <h4>Bullet and Numbered Lists</h4>
        <ul>
          <li>Use the list or numbered item feature of your word processor when creating lists rather than formatting the list only with tabs and indents.</li>
          <li>Use numbered lists for a set of items presented in a sequence.</li>
          <li>Use bullet lists for a set of items that do not require a sequence.</li>
        </ul>


        <h4>Highlighted Text</h4>
        <ul>
          <li><strong>Color as indicator:</strong> Color should not be the only indicator for meaning. Use text to make sure the meaning is clear.</li>
          <li><strong>Contrast Ratio:</strong> Text and interactive elements should have a color contrast ratio of at least 4.5:1. Use the <a href="https://webaim.org/resources/contrastchecker/" target="_blank" rel="noopener">WebAIM Contrast Checker</a> or reach out to the Nursing Design Team for support.</li>
          <li><strong>Color blindness:</strong> Red/green color blindness is the most common, so avoid green on red or red on green. (Think especially about avoiding using red and green for “bad” and “good” indicators).</li>
        </ul>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Mismatched Formatting
      </summary>
      <div class="sub-content">
        <p>Ensure that formatting remains consistent throughout the syllabus. The most effective way to address formatting issues is to use two screens: compare the published syllabus with the editor view. This approach helps you quickly spot any inconsistencies in how the text appears.</p>
        <p>It is not recommended to copy and paste content into Simple Syllabus. However, if you choose to copy and paste, it is critical to paste without formatting.</p>
        <ul>
          <li><strong>PC users:</strong> Control + Shift + V</li>
          <li><strong>Mac users:</strong> Command + Option + Shift + V</li>
          <li>If you forget to do this, you can also highlight the text and select the “Clear Formatting” option on the toolbar (shown below).</li>
        </ul>
        <img src="images/mismatched-1.png" alt="Clear Formatting button on the Simple Syllabus toolbar" />
      </div>
    </details>
  </details>


  <!-- ==================== 3. COURSE AND INSTRUCTOR INFORMATION ==================== -->
  <details class="category-group" open>
    <summary class="category-header">
      <span class="chevron"></span>
      Course and Instructor Information
    </summary>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Incorrect Meeting Times/Locations
      </summary>
      <div class="sub-content">
        <p>The Meeting Time and Location is now set in the scheduling system. <strong>Note:</strong> Classes at RELLIS or McAllen will NOT populate. Faculty should manually add the location.</p>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Incorrect Instructor Information
      </summary>
      <div class="sub-content">
        <h4>Incorrect Instructors Listed</h4>
        <p>If the instructors listed are incorrect, please do not add or edit these within Simple. Contact Leah Chavez and Ashley Swinney. This data is pulled from Howdy. For the purposes of course evaluations, it is important that we correct this on the Howdy side, not within Simple Syllabus.</p>


        <h4>Instructor Type</h4>
        <p>Please choose from one of the following:</p>
        <ul>
          <li>Course Lead</li>
          <li>Clinical Faculty</li>
        </ul>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Missing or Incomplete Course Special Course Designation
      </summary>
      <div class="sub-content">
        <p>Specify grading policies that correspond with the Special Course Designation. For example, a Writing Intensive (W) course requires students to pass all writing components to earn a grade in the course.</p>
        <p>Please note that some grading policies or assignments in a course with a Special Course Designation may not be changed without approval from the appropriate Curriculum Committee. If you have any questions, please talk with the Academic Dean.</p>
        <p><strong>Resources:</strong> <a href="https://writingcenter.tamu.edu/index.html" target="_blank" rel="noopener">University Writing Center</a></p>
      </div>
    </details>
  </details>


  <!-- ==================== 4. GRADING POLICIES ==================== -->
  <details class="category-group" open>
    <summary class="category-header">
      <span class="chevron"></span>
      Grading Policies
    </summary>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Description of Graded Items
      </summary>
      <div class="sub-content">
        <p>Any graded item (quiz, discussion board, exam, etc.) must include a description within the grading policies section.</p>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Criteria for Pass/Fail or Satisfactory/Unsatisfactory Grades
      </summary>
      <div class="sub-content">
        <p>Include a description of what qualifies as passing and failing.</p>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Class Participation
      </summary>
      <div class="sub-content">
        <p>If class participation counts for more than 10% of the final grade, the syllabus must clearly define how participation is evaluated using a well-defined rubric. This rubric should specify what constitutes participation and how points are awarded. For more information, see <a href="https://student-rules.tamu.edu/rule10/" target="_blank" rel="noopener">Student Rule 10</a>.</p>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Grading Policy Changes
      </summary>
      <div class="sub-content">
        <p>Grading policies must be clearly defined in the syllabus and provided to students by the first class period. Faculty must not change the grading policy after the second class session. For more details, see <a href="https://student-rules.tamu.edu/rule10/" target="_blank" rel="noopener">Student Rule 10</a>.</p>
      </div>
    </details>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Late Work Policy
      </summary>
      <div class="sub-content">
        <ol>
          <li>Indicate whether or not the faculty member will accept late work.</li>
          <li>Identify any associated penalty if the faculty member accepts late work for evaluation.</li>
          <li>The late work policy should define what constitutes late work (e.g., submitting a deliverable after the established deadline). This is the most common item that is missing from course grading policies.</li>
        </ol>
        <p>Work submitted by a student as makeup work for an excused absence is not considered late work and is exempted from the late work policy (<a href="https://student-rules.tamu.edu/rule07/" target="_blank" rel="noopener">Student Rule 7</a>).</p>
      </div>
    </details>
  </details>


  <!-- ==================== 5. COURSE SCHEDULE ==================== -->
  <details class="category-group" open>
    <summary class="category-header">
      <span class="chevron"></span>
      Course Schedule
    </summary>


    <details class="sub-item">
      <summary class="sub-header">
        <span class="chevron"></span>
        Items to Include
      </summary>
      <div class="sub-content">
        <ul>
          <li>Include a list of topics, calendar of activities, all major assignment dates and exam dates.</li>
          <li>The calendar should cover the full semester (15 weeks for Fall/Spring; 10 weeks for Summer).</li>
