<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Circle of Competence – Practice 2 (Advanced & Personalized)</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 900px;
      margin: 20px auto;
      line-height: 1.5;
      padding: 0 10px;
    }
    h1, h2 {
      margin-top: 1.4em;
    }
    .card {
      border: 1px solid #bbb;
      border-radius: 8px;
      padding: 14px;
      margin: 14px 0;
      background: #fafafa;
    }
    .question-title {
      font-weight: bold;
      margin-bottom: 8px;
      font-size: 1.1em;
    }
    .feedback {
      margin-top: 8px;
      padding: 8px;
      border-radius: 6px;
      background: #fff;
      border-left: 4px solid #888;
      display: none;
    }
    .correct {
      border-left-color: green;
      color: green;
    }
    .incorrect {
      border-left-color: darkred;
      color: darkred;
    }
    button {
      margin-top: 6px;
      padding: 6px 10px;
      border-radius: 6px;
      border: 1px solid #666;
      cursor: pointer;
    }
  </style>
</head>
<body>

<h1>Circle of Competence – Practice 2 (Advanced & Personalized)</h1>
<p>
  This advanced exercise uses situations <strong>directly from your life</strong>:
  Subito English, HR marketing, value investing, Zapier automations,
  coding limitations, and your learning processes.  
  Many answers will look plausible — but only one fits the model properly.
</p>

<h2>Part A – Advanced Multiple-Choice Scenarios</h2>

<!-- Q1 -->
<div class="card">
  <div class="question-title">1. The HR Trade Fair Pitch</div>
  <p>
    You're preparing your pitch for the HR trade fair in Bologna.  
    You’ve never sold corporate training before, but you know teaching deeply.  
    You write a pitch based mostly on your knowledge of teaching,
    assuming the HR managers will understand your value automatically.
    <br><br>
    Circle of Competence analysis:
  </p>
  <label><input type="radio" name="q1" value="A"> A) You're inside your circle: if you’re great at teaching, HR will naturally understand the value.</label><br>
  <label><input type="radio" name="q1" value="B"> B) You are partially outside your circle: teaching competence doesn’t automatically translate to HR-business competence.</label><br>
  <label><input type="radio" name="q1" value="C"> C) This doesn’t relate to the Circle of Competence; it’s about confidence only.</label><br>
  <button onclick="checkQ(1)">Check</button>
  <div id="fb1" class="feedback"></div>
</div>

<!-- Q2 -->
<div class="card">
  <div class="question-title">2. Your Value Investing Spreadsheet</div>
  <p>
    You analyse a company using your valuation spreadsheet  
    (ROCE, gross profit, cash flows, intrinsic value).  
    The numbers look amazing.  
    But you can’t explain the company’s business model clearly  
    or the industry dynamics.
    <br><br>
    Circle of Competence diagnosis:
  </p>
  <label><input type="radio" name="q2" value="A"> A) Inside your circle: the spreadsheet is enough, numbers tell the whole story.</label><br>
  <label><input type="radio" name="q2" value="B"> B) Outside your circle: understanding numbers without understanding the business is false competence.</label><br>
  <label><input type="radio" name="q2" value="C"> C) You're competent because you’ve done value investing for years.</label><br>
  <button onclick="checkQ(2)">Check</button>
  <div id="fb2" class="feedback"></div>
</div>

<!-- Q3 -->
<div class="card">
  <div class="question-title">3. Coding Your Vocabulary System</div>
  <p>
    Your automated vocabulary system uses Zapier, Apps Script, Deepseek, and Sheets.  
    You want to add a new “brackets feature” and some complex logic.  
    You think: “It can’t be too hard, I’ll try to code it myself even if  
    I don’t really know JavaScript.”
    <br><br>
    Circle of Competence interpretation:
  </p>
  <label><input type="radio" name="q3" value="A"> A) Inside your circle: if you’ve used Zapier and Apps Script, you’re basically a developer.</label><br>
  <label><input type="radio" name="q3" value="B"> B) Outside your circle: you have some coding knowledge, but not enough for complex logic.</label><br>
  <label><input type="radio" name="q3" value="C"> C) Competence doesn’t apply to coding because it's all logic.</label><br>
  <button onclick="checkQ(3)">Check</button>
  <div id="fb3" class="feedback"></div>
</div>

<!-- Q4 -->
<div class="card">
  <div class="question-title">4. Evaluating HR Software Partnerships</div>
  <p>
    You want to partner with HR software companies.  
    You assume they will see your value immediately,  
    without researching their pricing models, sales cycles, or  
    what they actually care about (churn, usage, integrations).
    <br><br>
    What does the Circle of Competence say?
  </p>
  <label><input type="radio" name="q4" value="A"> A) You’re inside your circle because you know language training.</label><br>
  <label><input type="radio" name="q4" value="B"> B) You are outside your circle unless you understand how HR SaaS businesses operate.</label><br>
  <label><input type="radio" name="q4" value="C"> C) Partnerships are universal; competence doesn’t matter.</label><br>
  <button onclick="checkQ(4)">Check</button>
  <div id="fb4" class="feedback"></div>
</div>

<!-- Q5 -->
<div class="card">
  <div class="question-title">5. Travel Planning Confidence</div>
  <p>
    You feel confident planning complicated trips (Kyrgyzstan, Mexico, Argentina).
    You assume this competence applies to planning complex legal or tax structures  
    for your future business, even though you have no formal background in tax law.
    <br><br>
    Circle of Competence evaluation:
  </p>
  <label><input type="radio" name="q5" value="A"> A) Travel planning competence transfers directly to tax planning.</label><br>
  <label><input type="radio" name="q5" value="B"> B) You are outside your circle: both require planning, but the domains are unrelated.</label><br>
  <label><input type="radio" name="q5" value="C"> C) You are fully competent because you’re good at learning things fast.</label><br>
  <button onclick="checkQ(5)">Check</button>
  <div id="fb5" class="feedback"></div>
</div>

<h2>Part B – Personalized Written Reasoning</h2>
<p>
  These questions are based 100% on your real situations.
  The feedback will detect competence, boundaries, and your reasoning quality.
</p>

<!-- Reasoning 1 -->
<div class="card">
  <div class="question-title">6. Your Spreadsheet Trap</div>
  <p>
    Your daily spreadsheet tracks hourly rate by dividing daily earnings by hours worked.
    Explain in 3–6 sentences how relying on this single metric might
    put you <strong>outside your circle of competence</strong> when making  
    long-term strategic decisions for Subito English.
  </p>
  <textarea id="reason1" placeholder="Write your explanation..."></textarea>
  <button onclick="evaluateReasoning('reason1','fb6')">Evaluate</button>
  <div id="fb6" class="feedback"></div>
</div>

<!-- Reasoning 2 -->
<div class="card">
  <div class="question-title">7. “I Can Do It All Myself” Bias</div>
  <p>
    Explain why your tendency to learn many things (coding, marketing, design,
    video editing, investing, SEO, HR outreach) can be <strong>a strength</strong>
    but also <strong>a Circle-of-Competence risk</strong>.  
    3–6 sentences.
  </p>
  <textarea id="reason2" placeholder="Write your explanation..."></textarea>
  <button onclick="evaluateReasoning('reason2','fb7')">Evaluate</button>
  <div id="fb7" class="feedback"></div>
</div>

<script>
  const answers = {
    1: "B",
    2: "B",
    3: "B",
    4: "B",
    5: "B"
  };

  const explanations = {
    1: {
      A: "Incorrect. HR managers don’t think like teachers. You’re assuming your teaching competence transfers automatically — a classic circle boundary mistake.",
      B: "Correct. Teaching is inside your circle, but HR sales and value communication are new skill domains.",
      C: "Incorrect. This is exactly what the Circle of Competence is about."
    },
    2: {
      A: "Incorrect. Numbers don’t replace domain understanding.",
      B: "Correct. You understand valuation tools, but not the business itself — which is a competence gap.",
      C: "Incorrect. Years of experience don’t matter if the business is outside your knowledge."
    },
    3: {
      A: "Incorrect. Zapier ≠ full coding competence.",
      B: "Correct. You have partial competence, but not enough to handle real engineering logic.",
      C: "Incorrect. Coding absolutely involves competence boundaries."
    },
    4: {
      A: "Incorrect. Knowing teaching doesn’t mean knowing HR SaaS.",
      B: "Correct. Partnerships require understanding the partner’s business model — currently outside your circle.",
      C: "Incorrect. Competence matters enormously here."
    },
    5: {
      A: "Incorrect. Travel planning competence does not transfer to tax law.",
      B: "Correct. Different domains — the similarity (planning) is superficial.",
      C: "Incorrect. Learning fast isn’t the same as existing competence."
    }
  };

  function checkQ(num) {
    const radios = document.getElementsByName("q" + num);
    let choice = null;

    for (const r of radios) if (r.checked) choice = r.value;

    const fb = document.getElementById("fb" + num);
    fb.style.display = "block";

    if (!choice) {
      fb.className = "feedback incorrect";
      fb.innerHTML = "Please choose an answer.";
      return;
    }

    fb.className = (choice === answers[num]) ? "feedback correct" : "feedback incorrect";
    fb.innerHTML = explanations[num][choice];
  }

  function evaluateReasoning(id, fbId) {
    const text = document.getElementById(id).value.trim();
    const fb = document.getElementById(fbId);
    fb.style.display = "block";

    if (!text) {
      fb.className = "feedback incorrect";
      fb.innerHTML = "Write a few sentences first 🙂";
      return;
    }

    const t = text.toLowerCase();
    const hasBoundary = t.includes("limit") || t.includes("boundary") || t.includes("confine");
    const hasCompetence = t.includes("competence") || t.includes("competenza");
    const hasConsequence = t.includes("risk") || t.includes("errore") || t.includes("mistake") || t.includes("consequence");
    const hasLogic = t.includes("because") || t.includes("perché");
    const longEnough = text.length >= 120;

    let notes = [];

    if (hasBoundary && hasCompetence && hasConsequence && hasLogic && longEnough) {
      fb.className = "feedback correct";
      notes.push("Excellent reasoning. You clearly explained competence, boundaries, risks, and your logic.");
    } else {
      fb.className = "feedback incorrect";
      notes.push("Good start, but try to include:");
      if (!hasBoundary) notes.push("- Mention the boundary or limit of your competence.");
      if (!hasCompetence) notes.push("- Discuss competence explicitly.");
      if (!hasConsequence) notes.push("- Mention the consequences or errors caused by leaving your circle.");
      if (!hasLogic) notes.push("- Explain WHY (use 'because').");
      if (!longEnough) notes.push("- Add more detail (aim for at least 3–6 sentences).");
    }

    fb.innerHTML = notes.join("<br>");
  }
</script>

</body>
</html>
