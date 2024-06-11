# Objective

* Build a hosted, single page application which allows a user to discover the equipment sold by Caterpillar.
* Put in practice our HTML/CSS/Javascript skills to build out the UI and UX experience in the application.
* Build out a CI/CD pipeline using Github Actions that will run our unit tests, E2E tests, and deploy our application to AWS.

# Learning Objectives

Goals
--
* Be able to design layout and content using HTML/CSS
* Use templates and Javascript to dynamically build out content for the application
* Use media queries to change styling to make our application mobile-friendly
* Use best practices around accessibility for our application
* Provide dynamic interactions in the application using Javascript
* Leverage Github Actions to provide a CI/CD pipeline for the application
* Use Cypress to build out E2E tests to be run in our CI/CD pipeline
* Use AWS CDK to deploy the application to a public S3 bucket in our CI/CD pipeline

# Milestones
1. Build out the mobile-friendly header and single card layout (front + back) using HTML and CSS
2. Populate the entire list of equipment dynamically using Javascript and HTML templates
3. Add dynamic user interaction to elements in the application using Javascript (filtering, searching, flipping card, scrolling card, changing unit system, …)
4. Create E2E tests using Cypress to verify the structure of the application as well as the interactions
5. Build a CI/CD pipeline using Github Actions to be triggered on Pull Requests that run the E2E tests
6. Enhance the CI/CD pipeline using AWS CDK to build out a publicly website hosted in AWS via S3

# Requirements

<table>
  <thead>
    <tr>
      <th>Requirement</th>
      <th>Issue(s)</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/1">Milestone 1 - Basic Layout / Styling</a></td>
    </tr>
    <tr>
      <td>Header
        <ul>
          <li>Caterpillar logo</li>
          <li>Application name</li>
          <li>Branded with Caterpillar coloring</li>
          <li>Dropdown with list of equipment categories</li>
          <li>Icon for access to unit system modal</li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/1">Header - Logo and App Name</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/2">Header - Category Dropdown</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/3">Header - Unit System Icon</a></li>
        </ul>
      </td>
      <td>
        <i>Remember for the first milestone we are only focused on layout and style so just use placeholder text for your dropdown.</i>
      </td>
    </tr>
    <tr>
      <td>Container <ul><li>Search Input</li></ul></td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/4">Container - Layout Container for Multiple Cards</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/5">Container - Search Input</a></li>
        </ul>
      </td>
      <td><i>Recommend focusing on using Flexbox for layout everywhere</i></td>
    </tr>
    <tr>
      <td>Card Front</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/6">Card - Front Layout</a></li>
        </ul>
      </td>
      <td><i>The card is meant to give you a pattern you can follow but if you want to get a bit creative with it, go for it!</i></td>
    </tr>
    <tr>
      <td>Card Back</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/7">Card - Back Layout</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Mobile Friendly</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/8">Mobile Friendly</a></li>
        </ul>
      </td>
      <td>Put to use your responsive design skills and make the application work in for mobile screen sizes.</td>
    </tr>
    <tr>
      <td>Unit System Modal</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/9">Modal - Unit System</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/2">Milestone 2 - Dynamic Population</a></td>
    </tr>
    <tr>
      <td>Populate the category dropdown list with all unique categories</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/10">Auto-populate Category Dropdown</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Auto-populate Card Content<ul><li>Front-side<ul><li>Equipment Name</li><li>Equipment Image</li><li>Primary specifications list</li></ul><li>Back-side</li><ul><li>Dropdown of specification categories</li><li>List of specifications: title | value</li></ul></ul></td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/11">Auto-populate Equipment Cards</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/3">Milestone 3 - Interactions</a></td>
    </tr> 
    <tr>
      <td>Changing category dropdown</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/12">Category Drop-down - onChange</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Clicking the specifications button</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/13">Specifications Button - onClick</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Clicking the back button</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/14">Back Button - onClick</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Changing the specifications category dropdown</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/15">Specifications Category Drop-down - onChange</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Changing the search input</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/16">Search Input - onKeyup</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Toggling modal visibility clicking icon</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/17">Unit System Modal icon - onClick</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Closing modal</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/18">Unit System Modal - onClose</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Changing unit system</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/19">Unit System Modal - onChange</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/4">Milestone 4 - End-to-End Tests</a></td>
    </tr>
    <tr>
      <td>Cypress Tests<ul><li>Header</li><li>Unit System Modal</li><li>Search</li><li>Card</li></ul></td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/20">E2E - Header</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/21">E2E - Unit System Modal</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/22">E2E - Search</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/23">E2E - Card</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/5">Milestone 5 - Pipeline</a></td>
    </tr>
    <tr>
      <td>Pipeline setup</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/24">Pipeline - Lint Step</a></li>
          <li><a href="https://github.com/Svjard/catcards/issues/25">Pipeline - Cypress Step</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/6">Milestone 6 - Deployment/AWS</a></td>
    </tr>
    <tr>
      <td>Setting up the needed infrastructure</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/26">Deployment - Build out deployment infrastructure via AWS CDK</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Adding deployment step to the pipeline</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/catcards/issues/27">Deployment - Add deployment step to pipeline</a></li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>

# User Interaction and Design

## Milestone 1

[Web](https://drive.google.com/file/d/12Mztv-w0nCktudyDaCjZLo1bhgLCjsf-/view?usp=share_link)
[Mobile](https://drive.google.com/file/d/1T3IoHC9hHclJOcggTkekIkoN5xcM_vN-/view?usp=share_link)

## Milestone 2

[Web](https://drive.google.com/file/d/1XzCNrH148D1X8NIu16sJ2KxKInsL3QfJ/view?usp=share_link)
[Mobile](https://drive.google.com/file/d/1nBepiZa7g66Y89mXrIl-y60N3IYrJ3-O/view?usp=share_link)

## Milestone 3

[Interactions](https://drive.google.com/file/d/10AY4eOg4uBtQdbzpn2wzj3ZBMurQXY6v/view?usp=share_link)

## Full Demo

[Demo](https://drive.google.com/file/d/1kc2sLP1tzvLRlicZorIsC__k5sjvPonp/view?usp=share_link)