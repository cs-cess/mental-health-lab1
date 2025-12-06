User story format(5):
1. As a busy professional, I want to view short, actionable stress reduction tips, so that I can easily incorporate them into my workday breaks.
2. As a user needing motivation, I want to see a new positive affirmation displayed on the homepage every day, so that I can start my morning with an encouraging thought.
3. As a user who visits at night, I want to have the option to switch to a dark mode, so that I can read the content comfortably without eye strain.
4. As a first-time visitor, I want to see a clear navigation bar with links to the main topics, so that I can easily find the main sections like 'Breathing' and 'AI Support'.
5. As a user exploring mental health, I want to read background information on common relaxation techniques, so that I can choose one that suits my needs.

User Stories with Acceptance Criteria (Gherkin) (5)
6. As a user seeking support (AI Feature), I want the AI feature to generate a personalized, uplifting message based on my prompt, so that I feel instantly supported and acknowledged.

Acceptance Criteria
Given I am on the AI Support Page

When I enter the text "I feel overwhelmed by my to-do list" into the prompt box and click 'Generate'

Then the system sends the text to the HuggingFace API

And I see an AI-generated message offering a simple, calming suggestion displayed on the screen within 5 seconds.

7. As a stressed student (Breathing Guide), I want to find a simple, guided breathing exercise, so that I can quickly calm my anxiety before a meeting or exam.

Acceptance Criteria
Given I navigate to the "4-7-8 Breathing" page

When the page loads completely

Then the page clearly displays numbered instructions for inhaling, holding, and exhaling

And the exercise is designed to require no more than 3 minutes to complete.

8. As a user viewing informational content (Readability), I want the page to be divided into clear, readable sections, so that I can quickly scan the article and extract the main points without reading dense text.

Acceptance Criteria
Given I navigate to the "Stress Reduction Tips" page

When the page finishes rendering

Then the content is presented using Markdown formatting (headings, bold text, and bullet points)

And the page does not contain any single paragraph longer than five continuous lines of text.

9. As a mobile user (Responsiveness),I want the layout to adapt to my phone screen,so that the site is usable and accessible while I'm on the go.

Acceptance Criteria
Given I am viewing the site on a mobile device (screen width $< 600$ pixels).

When I navigate to any content page

Then the main navigation menu collapses into a hamburger icon

And all content text wraps cleanly within the screen width without requiring horizontal scrolling.

10. As a developer (Performance), I want the site to load all static assets quickly, so that users have a positive, non-frustrating experience when seeking support.

Acceptance Criteria
Given I open the Home Page on a typical internet connection

When the browser sends the initial request to the GitHub Pages host

Then all critical static assets (HTML, CSS, initial JavaScript) are loaded

And the main content of the page is visible to the user within 2 seconds.