# English Teaching
Web applications for school subjects
🇬🇧 Irregular Verbs Assessment Tool

A web application designed for the rigorous testing and acquisition of English irregular verb paradigms. This tool employs a blind assessment methodology, deferring feedback until submission to simulate formal examination conditions and ensure accurate memory recall.

Status: Production Ready (Standalone Architecture)

# Key Features

-Single-File Architecture: The entire application logic, styling, and dataset are encapsulated within a single HTML5 file, eliminating the need for installation or complex build pipelines.

-Deferred Feedback Mechanism: Adopts an "examination logic" where correctness is evaluated only upon final submission, preventing reliance on immediate hints.

-Configurable Assessment: Users can select test batches of 10, 20, or 30 verbs, or opt for a Comprehensive Assessment involving the full 55-verb fundamental dataset.

-Responsive Design: Optimized interface ensuring full usability across desktop, tablet, and mobile viewports.

-Automated Evaluation: Provides immediate scoring metrics and detailed error analysis post-submission.

# Usage Instructions

-Web Deployment (Recommended)

-For optimal accessibility, the application is designed to be hosted on static file services such as GitHub Pages or Netlify.

-Navigate to the deployed URL.

# Local Execution

The application requires no runtime environment (Node.js, npm) or local server configuration.

-Download the index.html file.

-Execute the file using any modern web browser (Chrome, Edge, Safari, Firefox).

-Proceed with the assessment.

# Technical Overview

To maximize portability and eliminate dependency management, this project utilizes a client-side compilation strategy. Libraries are loaded via CDN, ensuring the file remains platform-agnostic.

-Core Framework: React 18 (via UNPKG)

-Compiler: Babel Standalone (Client-side JSX transformation)

-Styling: Tailwind CSS (Runtime CDN)

-Assets: Lucide React (Inline SVG implementation)

# Configuration

The verb dataset is stored within the VERBS_DATA constant in the index.html file. To modify the dataset:

-Open index.html in a code editor.

-Locate the const VERBS_DATA array.

-Append new entries strictly adhering to the following JSON object structure:

{ inf: 'infinitive', past: 'simple_past', part: 'past_participle', trans: 'translation' },


# Performance Notice

Due to the use of Babel Standalone for in-browser transpilation, a negligible initialization delay may occur on legacy hardware. This architectural choice is intentional to prioritize portability over initial load optimization.

Designed for rigorous self-assessment and educational efficiency.
