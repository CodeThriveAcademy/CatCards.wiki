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
      <td colspan="3"><a href="https://github.com/Svjard/catcards/milestone/1">Milestone #1 - Layout & Styling</a></td>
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
          <li><a href="https://github.com/Svjard/catcards/issues/4">Container - Layout Container for Multiple Cards</a></li>
        </ul>
      </td>
      <td>
        <i>Remember for the first milestone we are only focused on layout and style so just use placeholder text for your dropdown.</i>
      </td>
    </tr>
  </tbody>
</table>
