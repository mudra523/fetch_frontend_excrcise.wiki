<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Fetch Frontend Take-Home Exercise - README</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      margin: 0 auto;
      max-width: 900px;
      padding: 20px;
    }
    h1, h2, h3 {
      margin-top: 1.2em;
      margin-bottom: 0.5em;
    }
    ul, ol {
      margin: 0 0 1em 2em;
    }
    code, pre {
      background-color: #f4f4f4;
      padding: 4px;
      border-radius: 4px;
    }
    hr {
      margin: 2em 0;
    }
    .screenshots img {
      max-width: 100%;
      margin: 10px 0;
    }
    .live-link,
    .repo-link {
      font-weight: bold;
    }
  </style>
</head>
<body>

<h1>Fetch Frontend Take-Home Exercise</h1>

<p>
  Here at <strong>Fetch</strong>, we love dogs, and hope you do too! This project is a simple
  frontend application designed to help dog-lovers search through a database of shelter dogs, 
  in hopes of finding these lucky dogs a new forever home.
</p>

<hr />

<h2>Table of Contents</h2>
<ol>
  <li><a href="#project-overview">Project Overview</a></li>
  <li><a href="#general-requirements">General Requirements</a></li>
  <li><a href="#additional-requirements">Additional Requirements</a></li>
  <li><a href="#how-to-submit">How to Submit</a></li>
  <li><a href="#evaluation-criteria">Evaluation Criteria</a></li>
  <li><a href="#api-reference">API Reference</a></li>
  <li><a href="#screenshots">Screenshots</a></li>
  <li><a href="#live-demo">Live Demo</a></li>
  <li><a href="#local-setup">Local Setup</a></li>
</ol>

<hr />

<h2 id="project-overview">Project Overview</h2>
<p>
  This repository contains a Next.js application that uses <strong>Ant Design (Antd)</strong> for UI 
  components and <strong>Axios</strong> for handling HTTP requests. Its core functionality revolves around:
</p>
<ul>
  <li>A login screen where users enter their name and email.</li>
  <li>Authentication against Fetch’s provided endpoints, storing an HTTP-only cookie.</li>
  <li>A search interface for browsing available dogs with filtering, sorting, and pagination.</li>
  <li>A “favorites” feature that allows the user to select dogs, then generate a match from those favorites.</li>
</ul>

<hr />

<h2 id="general-requirements">General Requirements</h2>
<ol>
  <li>
    <strong>Login Screen</strong>:
    <ul>
      <li>Collect user name and email.</li>
      <li>Use these to hit the <code>/auth/login</code> endpoint for authentication.</li>
    </ul>
  </li>
  <li>
    <strong>Search Page</strong> (accessible after successful login):
    <ul>
      <li>Filter dogs by <strong>breed</strong>.</li>
      <li>Paginate dog results.</li>
      <li>Sort results by breed (ascending or descending). The default sort is alphabetical (ascending).</li>
      <li>Display all fields of each dog object (except <code>id</code>).</li>
      <li>Select “favorite” dogs. Then, generate a single match by sending all favorite dog IDs to <code>/dogs/match</code>.</li>
    </ul>
  </li>
  <li>
    Have fun with the design! You can use a component library or any additional tech that showcases your strengths.
  </li>
</ol>

<hr />

<h2 id="additional-requirements">Additional Requirements</h2>
<ul>
  <li>The application must be hosted online (so it can be visited and tested).</li>
  <li>The source code must be in a Git repository and publicly hosted (GitHub, GitLab, etc.).</li>
  <li>Include documentation on how to run your application locally.</li>
</ul>

<hr />

<h2 id="how-to-submit">How to Submit</h2>
<p>
  Please provide a link to your deployed site and a link to your public repository through Greenhouse.
</p>

<hr />

<h2 id="evaluation-criteria">How Will This Exercise Be Evaluated?</h2>
<p>
  An engineer will review your submission. You will be evaluated on:
</p>
<ul>
  <li>Code quality</li>
  <li>Use of best practices</li>
  <li>Fulfillment of the minimum requirements</li>
  <li>Site usability/UX</li>
</ul>
<p>
  If you prefer your repository to be private, please coordinate with your recruiter to grant access to the reviewer.
</p>

<hr />

<h2 id="api-reference">API Reference</h2>
<p>
  The base URL for all requests is: 
  <a href="https://frontend-take-home-service.fetch.com" target="_blank" rel="noopener noreferrer">
    https://frontend-take-home-service.fetch.com
  </a>
</p>

<h3>Data Model</h3>
<pre>
interface Dog {
  id: string;
  img: string;
  name: string;
  age: number;
  zip_code: string;
  breed: string;
}

interface Location {
  zip_code: string;
  latitude: number;
  longitude: number;
  city: string;
  state: string;
  county: string;
}

interface Coordinates {
  lat: number;
  lon: number;
}
</pre>

<h3>Authentication</h3>
<p>
  You must call <code>POST /auth/login</code> with <code>name</code> and <code>email</code> 
  in the request body. A successful login returns a <code>fetch-access-token</code> cookie. 
  Include this cookie with all subsequent calls (<strong>credentials must be included</strong>).
</p>

<h4>POST /auth/login</h4>
<pre>
// API Request Example
fetch('https://frontend-take-home-service.fetch.com/auth/login', {
  method: 'POST',
  credentials: 'include',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: "User Name",
    email: "user@example.com"
  })
});
</pre>

<p>A valid response includes the <code>fetch-access-token</code> in the HTTP-only cookie. Expires in 1 hour.</p>

<h4>POST /auth/logout</h4>
<p>Ends the user’s session, invalidating the cookie.</p>

<h3>Dogs Endpoints</h3>

<h4>GET /dogs/breeds</h4>
<p>Returns an array of all possible breed names.</p>

<h4>GET /dogs/search</h4>
<p>Query parameters:</p>
<ul>
  <li><strong>breeds</strong> - array of breeds (optional)</li>
  <li><strong>zipCodes</strong> - array of zip codes (optional)</li>
  <li><strong>ageMin</strong> - minimum age (optional)</li>
  <li><strong>ageMax</strong> - maximum age (optional)</li>
  <li><strong>size</strong> - number of results (default 25)</li>
  <li><strong>from</strong> - cursor for pagination</li>
  <li><strong>sort</strong> - e.g. <code>sort=breed:asc</code>. Can sort by <code>breed</code>, <code>name</code>, or <code>age</code>.</li>
</ul>

<h4>Response Object</h4>
<pre>
{
  "resultIds": string[], // array of matched dog IDs
  "total": number,       // total number of results
  "next": string,        // query for next page (optional)
  "prev": string         // query for previous page (optional)
}
</pre>

<h4>POST /dogs</h4>
<p>
  Supply an array of <strong>dog IDs</strong> in the body (up to 100). Returns an array of the corresponding dog objects.
</p>

<h4>POST /dogs/match</h4>
<p>
  Supply an array of <strong>dog IDs</strong> in the body. Returns a single ID representing the matched dog:
</p>
<pre>
{
  "match": string // matched dog ID
}
</pre>

<h3>Locations Endpoints</h3>
<h4>POST /locations</h4>
<p>
  Supply an array of <strong>ZIP codes</strong> (up to 100). Returns an array of <code>Location</code> objects.
</p>

<h4>POST /locations/search</h4>
<p>
  Supply filters for city, states, or a geographic bounding box. You can also specify <code>size</code> and
  <code>from</code> for pagination. Returns an object:
</p>
<pre>
{
  "results": Location[], // array of matching locations
  "total": number        // total number of matched locations
}
</pre>

<p>
  The maximum total number of ZIP codes matched by a single query is 10,000.
</p>

<hr />

<h2 id="screenshots">Screenshots</h2>
<p class="screenshots">
  <!-- Replace these placeholders with your actual images if desired -->
  <strong>Welcome Page</strong><br />
  <img src="welcome-page-screenshot.png" alt="Welcome Page Screenshot" />

  <strong>Login Page</strong><br />
  <img src="login-page-screenshot.png" alt="Login Page Screenshot" />

  <strong>Home Page (Dog Search)</strong><br />
  <img src="home-page-screenshot.png" alt="Home Page Screenshot" />
</p>

<hr />

<h2 id="live-demo">Live Demo</h2>
<p>
  Check out the live demo here:
  <span class="live-link">[Your Deployed Project Link]</span>
</p>

<hr />

<h2 id="local-setup">Local Setup</h2>
<ol>
  <li><strong>Clone the repository</strong> from GitHub:
    <pre>git clone [Your Repository URL]</pre>
  </li>
  <li>Navigate into the project directory:
    <pre>cd [project-folder]</pre>
  </li>
  <li>Install dependencies:
    <pre>npm install</pre>
    or
    <pre>yarn install</pre>
  </li>
  <li>Start the local development server:
    <pre>npm run dev</pre>
    or
    <pre>yarn dev</pre>
  </li>
  <li>Open your browser at:
    <pre>http://localhost:3000</pre>
  </li>
  <li>Log in with any name and email to authenticate and start using the application.</li>
</ol>

<hr />

<p>
  Source for this exercise can be found at 
  <a href="https://frontend-take-home.fetch.com/" target="_blank" rel="noopener noreferrer">
    https://frontend-take-home.fetch.com/
  </a>.
</p>

<p class="repo-link">
  <strong>GitHub Repository:</strong> [Your Public Repo Link]
</p>

</body>
</html>
