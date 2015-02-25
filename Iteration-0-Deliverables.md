**User Stories:**

1. As a chemist, I would like to upload a params file to the website so that I can run my mass spectrometry data with the right parameters.

* Given I am on the params upload page
* And I select a document to upload
* And I press the submit button
* Then I should be on the "review and run" page

2. As a chemist, I would like to upload a mass spectrometry xml data file to the website so that I can run my mass spectrometry data.

* Given I am on the upload xml page
* And I select a document to upload
* And I enter an accurate email
* And I press the submit button
* Then I should be on the "params upload" page

3. As a chemist, I would like to run the mass spectrometry program on my data and parameters so that I can see the results.

* Given that I am on the "review and submit" page
* And I press the submit button
* I should be on the "final results" page

4. As a chemist, I would like to get my results back on my data by web

* Given that I am on the "final results" page
* And I press the "download" button
* Then I should download the file

