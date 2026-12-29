<a href="https://samonwitasarker.pages.dev">
  <img src="assets/hello.svg" width="100%" alt="A paper case file with a pink tab waves hello beside a speech bubble that types: Hi, I'm Samonwita. Under it: CSE '27, CUET, open to full-stack and AI roles, remote. I build LLM-backed products end to end, and I research how to make a model's predictions explainable.">
</a>

<p align="center">
  <a href="https://samonwitasarker.pages.dev"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-samonwitasarker.pages.dev-FF7EB6?style=for-the-badge&labelColor=111111"></a>
  <a href="https://samonwitasarker.pages.dev/Samonwita_Sarker_Resume.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-Download_PDF-FFE14D?style=for-the-badge&labelColor=111111"></a>
  <a href="https://www.linkedin.com/in/samonwita-sarker-a87737262/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-4C8DFF?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=111111"></a>
  <a href="mailto:sarker.samonwita@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Write_to_me-22C06A?style=for-the-badge&logo=gmail&logoColor=white&labelColor=111111"></a>
</p>

I'm a full-stack engineer building LLM-backed products end to end: React and
Next.js front ends, Node.js and Python back ends, and the guardrails, evaluation
and data pipelines around the model. I study Computer Science and Engineering at
CUET in Chattogram, Bangladesh, and graduate in 2027. Half my time goes to building software and the other half to
research on explainable AI and NLP. I like problems where the engineering and
the reasoning both have to hold up: a model whose predictions you can defend, an
extension that keeps a promise about your privacy, a schema that stays correct
as it grows.

## Right now

- **Looking for** full-stack and AI engineering roles: remote, or on site after I graduate in 2027.
- **Writing** my undergraduate thesis on grapheme-aware Bangla and English scene text recognition: reading text off photographs where Bangla and Latin script share a frame.
- **Led** the five-person crawler team for [Cortex](https://github.com/BdREN-Innovation/Cortex), a RAG assistant that crawls a website into a vector database and answers questions with citations, on my industrial attachment at BdREN Innovation, 3 to 21 September 2026. I built the CUET scraper in Python: 735 documents, 382 faculty profiles and 1,106 linked files, each traced back to its source.
- **Before that,** May to August 2026, I authored 70+ long-horizon evaluation tasks for agentic AI at Fleet AI, and QA-reviewed other contributors' tasks before they shipped.

## Selected work

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://bloop-ptsd.pages.dev/"><img src="assets/bloop.gif" width="100%" alt="Bloop: the globe of NASA's ocean temperature turns on the home page, Start listening opens the intro, then the needle is moved across the world map with the arrow keys as the temperature and rain readout under it changes."></a>
      <h3><a href="https://github.com/PratikDev/bloop">Bloop</a></h3>
      Plays NASA's ocean temperature and rainfall imagery as live sound, so people who cannot see the maps can explore them by ear, by keyboard or in braille. I owned the interface and accessibility, with the most commits on the team: a keyboard-driven map that a screen reader announces once per move, captions and a Describe mode, low-vision themes, layouts down to a 320px phone, and Bangla for every string. <b>First runner-up, NASA Space Apps Challenge 2026, Chattogram.</b><br><br>
      <code>Next.js</code> <code>TypeScript</code> <code>Web Audio</code><br><br>
      <a href="https://bloop-ptsd.pages.dev/">Live</a> · <a href="https://github.com/PratikDev/bloop">Code</a> · <a href="https://samonwitasarker.pages.dev/work/bloop">Case study</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://stocktake.web-applications.workers.dev/"><img src="assets/stocktake.gif" width="100%" alt="Stocktake: asking 'What should I reorder this week, and from whom?', the assistant's lookups print one by one, then a linked answer and a proposed order with a Write this draft button."></a>
      <h3><a href="https://github.com/SamisDone/StockTake">Stocktake</a></h3>
      I rebuilt my PHP course project from the schema up. In the original, stock on hand was a number any screen could overwrite; now every sale, receipt, return, write-off and count is a signed line in an append-only ledger, and the rules are SQLite triggers, so no app bug or hand-written query can get round them. Ask, a streamed LLM assistant, answers through nine typed, read-only tools: the model never writes SQL and links only to records the tools returned, so it is safe to hand to staff. 495 tests, and every push deploys.<br><br>
      <code>Next.js</code> <code>TypeScript</code> <code>Cloudflare D1</code> <code>Workers AI</code><br><br>
      <a href="https://stocktake.web-applications.workers.dev/">Live demo</a> · <a href="https://github.com/SamisDone/StockTake">Code</a> · <a href="https://samonwitasarker.pages.dev/work/stocktake">Case study</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://p01--holdfast--vt7f976qdfrm.code.run/"><img src="assets/holdfast.gif" width="100%" alt="Holdfast: Alice and Bob both order the last 5 ladders at the same moment. Bob's order is held for 15 minutes, and Alice's page says that nothing was ordered because 0 are available."></a>
      <h3><a href="https://github.com/SamisDone/holdfast">Holdfast</a></h3>
      An ordering API and partner site that never sells stock it does not have. If you check the stock and then save the order, orders sent at the same moment can all go through, so it locks the product rows in PostgreSQL before it counts: of 20 orders placed at once for the last 5 units, exactly 5 are accepted, and with the lock switched off all 20 are. Celery makes the PDF invoices, and if Redis is down the order still confirms and its invoice follows later. 46 Django, 15 front-end and 24 browser tests run on every push.<br><br>
      <code>Django</code> <code>PostgreSQL</code> <code>Celery</code> <code>Redis</code> <code>Next.js</code><br><br>
      <a href="https://p01--holdfast--vt7f976qdfrm.code.run/">Live demo</a> · <a href="https://github.com/SamisDone/holdfast">Code</a> · <a href="https://samonwitasarker.pages.dev/work/holdfast">Case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://parked2811.pages.dev/"><img src="assets/parked.gif" width="100%" alt="Parked: Ctrl+N opens the form, a title, progress note and next action are typed, files are dragged in from File Explorer, and Ctrl+S saves the checkpoint to the top of the list."></a>
      <h3><a href="https://github.com/SamisDone/Parked">Parked</a></h3>
      Saves where you stopped on a piece of work (a note, the next action, and the files and links you had open) so you can pick it up without rebuilding the context. The React interface never touches the database: every read and write goes through a typed Rust command that validates it first. Windows and Linux, no account.<br><br>
      <code>Rust</code> <code>Tauri 2</code> <code>React</code> <code>SQLite</code><br><br>
      <a href="https://parked2811.pages.dev/">Download</a> · <a href="https://github.com/SamisDone/Parked">Code</a> · <a href="https://samonwitasarker.pages.dev/work/parked">Case study</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://fileverge.pages.dev/"><img src="assets/fileverge.gif" width="100%" alt="Fileverge: two folders are chosen for a backup check, the comparison scans and verifies the files, the results appear and are filtered to the files that are not identical, and a changed text file opens side by side."></a>
      <h3><a href="https://github.com/SamisDone/Fileverge">Fileverge</a></h3>
      Checks whether a copy, such as a backup, really matches its original. Names, sizes and dates can look right while the contents are wrong, so it reads both copies, calls a file identical only when their SHA-256 hashes match, and gives every other file a reason. It never writes to either folder, and compared 100,000 files (5 GB) in 4.3 seconds on a warm cache.<br><br>
      <code>Rust</code> <code>Tauri 2</code> <code>React</code> <code>SQLite</code><br><br>
      <a href="https://fileverge.pages.dev/">Download</a> · <a href="https://github.com/SamisDone/Fileverge">Code</a> · <a href="https://samonwitasarker.pages.dev/work/fileverge">Case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://chromewebstore.google.com/detail/riphours/iagjeekneaalapjnnofnifleaiondbbb"><img src="assets/riphours.webp" width="100%" alt="RIPHours: time breakdown by site, daily limits and settings."></a>
      <h3><a href="https://github.com/SamisDone/RIPHours">RIPHours</a></h3>
      A Chrome time tracker that makes zero network requests, because most trackers send your whole browsing history to a server. Your tracked sites, limits and settings sync through Chrome's own storage instead of a backend, your time history stays on the device, and a site limit is a hard block. 500+ installs.<br><br>
      <code>JavaScript</code> <code>Chrome APIs</code><br><br>
      <a href="https://chromewebstore.google.com/detail/riphours/iagjeekneaalapjnnofnifleaiondbbb">Chrome Web Store</a> · <a href="https://github.com/SamisDone/RIPHours">Code</a> · <a href="https://samonwitasarker.pages.dev/work/riphours">Case study</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://chromewebstore.google.com/detail/tabsaver/emjeegpjecaljggipjdaofmlkoolikdk"><img src="assets/tabsaver.webp" width="100%" alt="TabSaver: the panel listing a saved session and its tabs."></a>
      <h3><a href="https://github.com/SamisDone/TabSaver-New">TabSaver</a></h3>
      Saves a working session as a snapshot that keeps its tab groups, which bookmarks flatten, and restores it in one click. 700+ installs.<br><br>
      <code>JavaScript</code> <code>Chrome APIs</code><br><br>
      <a href="https://chromewebstore.google.com/detail/tabsaver/emjeegpjecaljggipjdaofmlkoolikdk">Chrome Web Store</a> · <a href="https://github.com/SamisDone/TabSaver-New">Code</a> · <a href="https://samonwitasarker.pages.dev/work/tabsaver">Case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pierrafinal.vercel.app/"><img src="assets/pierra.gif" width="100%" alt="PIERRA: the site switches from French to English, then scrolls to the services."></a>
      <h3><a href="https://github.com/SamisDone/Pierra">PIERRA</a></h3>
      Paid client work: a bilingual English and French site for a Montreal exterior design firm, delivered from brief to deployment.<br><br>
      <code>Next.js</code> <code>Tailwind CSS</code><br><br>
      <a href="https://pierrafinal.vercel.app/">Live</a> · <a href="https://github.com/SamisDone/Pierra">Code</a> · <a href="https://samonwitasarker.pages.dev/work/pierra">Case study</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://resumeforge-sam.netlify.app/"><img src="assets/resumeforge.gif" width="100%" alt="ResumeForge: typing a name, job title and location into the builder updates the live preview beside it."></a>
      <h3><a href="https://github.com/SamisDone/ResumeForge">ResumeForge</a></h3>
      A resume builder with a live preview and in-browser PDF export. No account, no upload.<br><br>
      <code>React</code> <code>Tailwind CSS</code> <code>React Router</code><br><br>
      <a href="https://resumeforge-sam.netlify.app/">Live</a> · <a href="https://github.com/SamisDone/ResumeForge">Code</a> · <a href="https://samonwitasarker.pages.dev/work/resumeforge">Case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ai-powered-hospital-management-syst.vercel.app/"><img src="assets/medihub.gif" width="100%" alt="MediHub: scrolling the landing page of the hospital platform."></a>
      <h3><a href="https://github.com/SamisDone/AI-Powered-Hospital-Management-System">MediHub</a></h3>
      Hospital management with Gemini-written summaries of medical reports, and separate views for admins, doctors and patients. Built with a teammate; 18 of the 21 commits are mine.<br><br>
      <code>React</code> <code>Node.js</code> <code>Firebase</code> <code>Gemini API</code><br><br>
      <a href="https://ai-powered-hospital-management-syst.vercel.app/">Live</a> · <a href="https://github.com/SamisDone/AI-Powered-Hospital-Management-System">Code</a> · <a href="https://samonwitasarker.pages.dev/work/medihub">Case study</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://greenlight-ptsd.vercel.app/"><img src="assets/greenlight.gif" width="100%" alt="Greenlight: pressing keys 1, 5, 3 and 6 sends the simulated robot arm to touch each key on the keypad."></a>
      <h3><a href="https://github.com/SamisDone/GreenLight-IUT-Techathon-Hackathon">Greenlight</a></h3>
      Lets a robotics team test a motion change on a 3D arm in the browser before it reaches real hardware. Six inputs, from a joystick to a Gemini voice agent, run through one pipeline: an inverse-kinematics planner, a safety gate, then the executor, so no input can skip the gate. I wrote all of the software. <b>Finalist at IUT Techathon 2026.</b><br><br>
      <code>Next.js</code> <code>Three.js</code> <code>TypeScript</code> <code>Gemini API</code><br><br>
      <a href="https://greenlight-ptsd.vercel.app/">Live</a> · <a href="https://github.com/SamisDone/GreenLight-IUT-Techathon-Hackathon">Code</a> · <a href="https://samonwitasarker.pages.dev/work/greenlight">Case study</a>
    </td>
  </tr>
</table>

## Research

- **ACL 2026, first author.** [Still Loading@DravidianLangTech 2026: Telugu Prompt-Style Recovery using Multilingual Transformers](https://aclanthology.org/2026.dravidianlangtech-1.58/). Placed 7th in the shared task. [Code](https://github.com/priyontee-mojumder/Still-Loading-Prompt-Recovery-for-LLM-in-Telugu)
- **IEEE ICECTE 2026, peer reviewed.** [A Machine Learning and Explainable AI-Based Multiclass Police Fraud Prediction Scheme with SHAP Based Interpretability](https://ieeexplore.ieee.org/document/11429440). Every prediction comes with its SHAP attribution, so a flagged case traces back to the features that drove it.

## The portfolio

<a href="https://samonwitasarker.pages.dev"><img src="https://raw.githubusercontent.com/SamisDone/Professional-Portfolio-SST/main/docs/home-first-load.webp" width="100%" alt="The portfolio's home page loading: the tabs drop into place, pink tape goes down behind the name while each letter is read into place, and the proof figures print like a receipt."></a>

Built on one idea: every claim carries its receipt. Every number on it links to
whatever proves it, and every project picture is the real, running product.
[See it live](https://samonwitasarker.pages.dev) or
[read how it's made](https://github.com/SamisDone/Professional-Portfolio-SST).

## Toolbox

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=FFE14D">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-111111?style=flat-square&logo=javascript&logoColor=FFE14D">
  <img alt="Python" src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=FFE14D">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-111111?style=flat-square&logo=rust&logoColor=FFE14D">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-111111?style=flat-square&logo=cplusplus&logoColor=FFE14D">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-111111?style=flat-square&logo=php&logoColor=FFE14D">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-111111?style=flat-square&logo=databricks&logoColor=FFE14D">
  <img alt="React" src="https://img.shields.io/badge/React-111111?style=flat-square&logo=react&logoColor=FFE14D">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-111111?style=flat-square&logo=nextdotjs&logoColor=FFE14D">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-111111?style=flat-square&logo=tailwindcss&logoColor=FFE14D">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-111111?style=flat-square&logo=nodedotjs&logoColor=FFE14D">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-111111?style=flat-square&logo=fastapi&logoColor=FFE14D">
  <img alt="Django" src="https://img.shields.io/badge/Django-111111?style=flat-square&logo=django&logoColor=FFE14D">
  <img alt="Bun" src="https://img.shields.io/badge/Bun-111111?style=flat-square&logo=bun&logoColor=FFE14D">
  <img alt="REST APIs" src="https://img.shields.io/badge/REST_APIs-111111?style=flat-square&logo=openapiinitiative&logoColor=FFE14D">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-111111?style=flat-square&logo=postgresql&logoColor=FFE14D">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-111111?style=flat-square&logo=sqlite&logoColor=FFE14D">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-111111?style=flat-square&logo=redis&logoColor=FFE14D">
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare_Workers-111111?style=flat-square&logo=cloudflareworkers&logoColor=FFE14D">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=FFE14D">
  <img alt="Gemini API" src="https://img.shields.io/badge/Gemini_API-111111?style=flat-square&logo=googlegemini&logoColor=FFE14D">
  <img alt="Workers AI" src="https://img.shields.io/badge/Workers_AI-111111?style=flat-square&logo=cloudflare&logoColor=FFE14D">
  <img alt="Claude API" src="https://img.shields.io/badge/Claude_API-111111?style=flat-square&logo=claude&logoColor=FFE14D">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-111111?style=flat-square">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-111111?style=flat-square&logo=pytorch&logoColor=FFE14D">
  <img alt="Hugging Face Transformers" src="https://img.shields.io/badge/Transformers-111111?style=flat-square&logo=huggingface&logoColor=FFE14D">
  <img alt="SHAP" src="https://img.shields.io/badge/SHAP-111111?style=flat-square">
</p>

On campus I'm Vice President (Organizing) of the CUET Computer Club, where I run
its workshops, bootcamps and intra-university events, and General Secretary of
the development wing of IEEE Computer Society CUET. Away from the keyboard I'm
President of the CUET MUN Club and Joint General Secretary of the CUET Debating
Society. Every certificate I hold, from hackathons
and MUN to courses and school olympiads, is on
[my certificates page](https://samonwitasarker.pages.dev/certificates).

<p align="center"><sub>Every picture above is the live project. All 35 projects are listed at <a href="https://samonwitasarker.pages.dev/repositories">samonwitasarker.pages.dev/repositories</a>.</sub></p>
