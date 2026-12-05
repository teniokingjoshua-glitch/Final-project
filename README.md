* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #040906;
  background-image:
    linear-gradient(rgba(16, 255, 96, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(16, 255, 96, 0.05) 1px, transparent 1px);
  background-size: 36px 36px;
  color: #e8f7ee;
  font-family: 'Segoe UI', Tahoma, sans-serif;
  line-height: 1.65;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

header {
  background: #060f0a;
  border-bottom: 1px solid #10ff60;
  padding: 1rem 1.5rem;
  position: sticky;
  top: 0;
  z-index: 10;
}

.topbar {
  max-width: 1050px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.brand {
  color: #10ff60;
  font-family: Consolas, monospace;
  font-size: 1.3rem;
  font-weight: bold;
  text-decoration: none;
}

.brand span {
  color: #ffffff;
}

nav ul {
  list-style: none;
  display: flex;
  gap: 0.75rem;
}

nav a {
  color: #e8f7ee;
  text-decoration: none;
  font-family: Consolas, monospace;
  font-size: 0.92rem;
  padding: 0.45rem 0.95rem;
  border: 1px solid transparent;
  border-radius: 4px;
}

nav a:hover,
nav a.active {
  color: #10ff60;
  border-color: #10ff60;
  background: rgba(16, 255, 96, 0.12);
}

main {
  max-width: 1050px;
  width: 100%;
  margin: 0 auto;
  padding: 2.2rem 1.5rem;
  flex: 1;
}

.hero {
  background: #08150e;
  border: 1px solid rgba(16, 255, 96, 0.45);
  border-left: 4px solid #10ff60;
  border-radius: 6px;
  padding: 2.2rem;
  margin-bottom: 2.2rem;
}

.tag {
  display: inline-block;
  font-family: Consolas, monospace;
  font-size: 0.8rem;
  color: #10ff60;
  background: rgba(16, 255, 96, 0.12);
  border: 1px solid rgba(16, 255, 96, 0.35);
  padding: 0.25rem 0.7rem;
  border-radius: 4px;
  margin-bottom: 0.9rem;
}

h1 {
  color: #10ff60;
  font-size: 2rem;
  margin-bottom: 0.75rem;
  text-shadow: 0 0 12px rgba(16, 255, 96, 0.28);
}

h2 {
  color: #10ff60;
  font-family: Consolas, monospace;
  font-size: 1.4rem;
  margin-bottom: 1rem;
  padding-bottom: 0.4rem;
  border-bottom: 1px solid rgba(16, 255, 96, 0.25);
}

h3 {
  color: #ffffff;
  margin-bottom: 0.55rem;
}

p {
  margin-bottom: 0.9rem;
}

.btn-row {
  display: flex;
  gap: 0.85rem;
  flex-wrap: wrap;
  margin-top: 1.2rem;
}

.btn {
  display: inline-block;
  padding: 0.65rem 1.25rem;
  font-family: Consolas, monospace;
  font-weight: bold;
  text-decoration: none;
  border-radius: 4px;
  border: 1px solid #10ff60;
}

.btn-fill {
  background: #10ff60;
  color: #041209;
}

.btn-fill:hover {
  background: transparent;
  color: #10ff60;
}

.btn-line {
  color: #10ff60;
  background: transparent;
}

.btn-line:hover {
  background: rgba(16, 255, 96, 0.14);
}

section {
  margin-bottom: 2.5rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
}

.card {
  background: #091710;
  border: 1px solid rgba(16, 255, 96, 0.28);
  border-radius: 6px;
  padding: 1.45rem;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.card:hover {
  transform: translateY(-3px);
  border-color: #10ff60;
}

.card.warning {
  border-color: rgba(255, 68, 95, 0.45);
}

.card.warning:hover {
  border-color: #ff445f;
}

.mini-label {
  display: block;
  font-family: Consolas, monospace;
  font-size: 0.78rem;
  color: #10ff60;
  margin-bottom: 0.4rem;
}

.card.warning .mini-label {
  color: #ff6b81;
}

ul.list {
  padding-left: 1.25rem;
}

ul.list li {
  margin-bottom: 0.55rem;
}

.sample-mail {
  background: #060e0a;
  border: 1px solid #ff445f;
  border-radius: 6px;
  padding: 1.35rem;
  font-family: Consolas, monospace;
  font-size: 0.9rem;
}

.mail-top {
  border-bottom: 1px dashed rgba(255, 255, 255, 0.25);
  padding-bottom: 0.65rem;
  margin-bottom: 0.85rem;
  color: #a9c7b5;
}

.bad {
  background: rgba(255, 68, 95, 0.2);
  color: #ff94a4;
  padding: 0 4px;
}

.diagram {
  background: #060e0a;
  border: 1px solid rgba(16, 255, 96, 0.35);
  border-radius: 6px;
  padding: 1.2rem;
  text-align: center;
}

.diagram svg {
  max-width: 100%;
  height: auto;
}

.caption {
  font-size: 0.84rem;
  color: #9ec0ac;
  margin-top: 0.6rem;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: #091710;
  border: 1px solid rgba(16, 255, 96, 0.3);
}

th, td {
  padding: 0.85rem;
  text-align: left;
  border-bottom: 1px solid rgba(16, 255, 96, 0.16);
}

th {
  background: rgba(16, 255, 96, 0.12);
  color: #10ff60;
  font-family: Consolas, monospace;
}

a.ext-link {
  color: #10ff60;
}

footer {
  background: #030705;
  border-top: 1px solid rgba(16, 255, 96, 0.3);
  text-align: center;
  padding: 1.5rem 1rem;
  font-family: Consolas, monospace;
  font-size: 0.86rem;
}

footer p {
  margin-bottom: 0.35rem;
}

.members {
  color: #10ff60;
  font-weight: bold;
}

@media (max-width: 680px) {
  h1 {
    font-size: 1.6rem;
  }
  .hero {
    padding: 1.5rem;
  }
}
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CyberShield | Phishing, Online Scams &amp; Social Engineering</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <div class="topbar">
            <a href="index.html" class="brand">CyberShield<span>_07</span></a>
            <nav aria-label="Main Navigation">
                <ul>
                    <li><a href="index.html" class="active">Home</a></li>
                    <li><a href="threats.html">Threats</a></li>
                    <li><a href="defense.html">Defense</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main>
        <section class="hero">
            <span class="tag">SYSTEM ALERT // ANTI-PHISHING & SCAM DEFENSE PROTOCOL</span>
            <h1>Phishing, Online Scams, and Social Engineering</h1>
            <p>
                Newbie cybercriminals usually don't bother breaking encryption. They start by exploiting human trust.
                Learn how different forms of deception work, such as fake emails, fake websites, and psychological
                manipulation.
                Also, find out how to protect your accounts and digital identity.
            </p>
            <div class="btn-row">
                <a href="threats.html" class="btn btn-fill">Explore Threat Examples</a>
                <a href="defense.html" class="btn btn-line">View Safety Guide</a>
            </div>
        </section>

        <section>
            <h2>Topic Overview</h2>
            <div class="cards">
                <article class="card">
                    <span class="mini-label">01 • DECEPTIVE MESSAGES</span>
                    <h3>Phishing Attacks</h3>
                    <p>
                        Fraudulent emails, SMS texts (smishing), and voice calls (vishing) disguised as trusted banks,
                        universities, or delivery couriers to steal login credentials and one-time passwords (OTPs).
                    </p>
                </article>

                <article class="card">
                    <span class="mini-label">02 • DIGITAL FRAUD</span>
                    <h3>Online Scams</h3>
                    <p>
                        Fake online storefronts, investment or task-based job scams, and tech-support popups engineered
                        to trick victims into sending money or downloading malicious software.
                    </p>
                </article>

                <article class="card">
                    <span class="mini-label">03 • HUMAN MANIPULATION</span>
                    <h3>Social Engineering</h3>
                    <p>
                        The psychological manipulation of emotions such as panic, urgency, curiosity, or respect for
                        authority to bypass a user's normal security habits.
                    </p>
                </article>
            </div>
        </section>

        <section>
            <h2>CORE OBJECTIVES & THREAT INSIGHTS</h2>
            <div class="cards">
                <div class="card">
                    <span class="mini-label">OBJECTIVES</span>
                    <h3>Website Goals</h3>
                    <ul class="list">
                        <li>Spot fake sender domains, urgent threats, and suspicious links early.</li>
                        <li>Recognize common emotional triggers used in social engineering.</li>
                        <li>Apply simple daily habits to protect accounts and personal data.</li>
                    </ul>
                </div>

                <div class="card">
                    <span class="mini-label">THREAT INSIGHTS</span>
                    <h3>Why Awareness Matters</h3>
                    <ul class="list">
                        <li>Over 90% of account breaches start with a phishing or social engineering lure.</li>
                        <li>Artificial deadlines ("Account closes in 2 hours") are designed to cause panic.</li>
                        <li>Pausing 10 seconds to verify a sender blocks most online scams.</li>
                    </ul>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <p>SYSTEM ALERT // ANTI-PHISHING & SCAM DEFENSE PROTOCOL • Phishing, Online Scams, and Social Engineering</p>
        <p class="members">Group Members: Horcerada, Queen Sabel | Tenio, King Joshua | Hermosura, Aleah Nicole</p>
    </footer>

</body>

</html>

<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Threat Matrix | Phishing, Online Scams &amp; Social Engineering</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

  <header>
    <div class="topbar">
      <a href="index.html" class="brand">CyberShield<span>_07</span></a>
      <nav aria-label="Main Navigation">
        <ul>
          <li><a href="index.html">Home</a></li>
          <li><a href="threats.html" class="active">Threats</a></li>
          <li><a href="defense.html">Defense</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <span class="tag">DEEP-DIVE ANALYSIS • ATTACK VECTORS</span>
      <h1>Anatomy of Digital Deception</h1>
      <p>
        Examine the four-stage lifecycle of a social engineering attack, inspect an interactive phishing email
        breakdown, and compare common scam techniques targeting students and online shoppers.
      </p>
    </section>

    <section>
      <h2>Social Engineering Attack Lifecycle
      </h2>
      <p>How cybercriminals move from gathering public details to compromising accounts.</p>
      <div class="diagram">
        <svg viewBox="0 0 880 160" role="img"
          aria-label="Four-step flowchart: Reconnaissance, Pretext Hook, Exploitation, and Compromise">
          <rect x="10" y="20" width="190" height="115" rx="6" fill="#091710" stroke="#10ff60" stroke-width="2" />
          <text x="105" y="55" fill="#10ff60" font-family="Consolas, monospace" font-size="13" font-weight="bold"
            text-anchor="middle">1. RECONNAISSANCE</text>
          <text x="105" y="82" fill="#e8f7ee" font-family="sans-serif" font-size="12" text-anchor="middle">Gathers
            public info</text>
          <text x="105" y="102" fill="#9ec0ac" font-family="sans-serif" font-size="11" text-anchor="middle">from social
            media</text>

          <line x1="200" y1="77" x2="235" y2="77" stroke="#10ff60" stroke-width="2" />
          <polygon points="235,72 245,77 235,82" fill="#10ff60" />

          <rect x="245" y="20" width="190" height="115" rx="6" fill="#091710" stroke="#ffbe3b" stroke-width="2" />
          <text x="340" y="55" fill="#ffbe3b" font-family="Consolas, monospace" font-size="13" font-weight="bold"
            text-anchor="middle">2. PRETEXT HOOK</text>
          <text x="340" y="82" fill="#e8f7ee" font-family="sans-serif" font-size="12" text-anchor="middle">Creates fake
            urgency</text>
          <text x="340" y="102" fill="#9ec0ac" font-family="sans-serif" font-size="11" text-anchor="middle">or reward
            message</text>

          <line x1="435" y1="77" x2="470" y2="77" stroke="#ffbe3b" stroke-width="2" />
          <polygon points="470,72 480,77 470,82" fill="#ffbe3b" />

          <rect x="480" y="20" width="190" height="115" rx="6" fill="#091710" stroke="#ff445f" stroke-width="2" />
          <text x="575" y="55" fill="#ff445f" font-family="Consolas, monospace" font-size="13" font-weight="bold"
            text-anchor="middle">3. EXPLOITATION</text>
          <text x="575" y="82" fill="#e8f7ee" font-family="sans-serif" font-size="12" text-anchor="middle">Victim clicks
            fake link</text>
          <text x="575" y="102" fill="#9ec0ac" font-family="sans-serif" font-size="11" text-anchor="middle">&amp; enters
            login / OTP</text>

          <line x1="670" y1="77" x2="705" y2="77" stroke="#ff445f" stroke-width="2" />
          <polygon points="705,72 715,77 705,82" fill="#ff445f" />

          <rect x="715" y="20" width="155" height="115" rx="6" fill="#091710" stroke="#10ff60" stroke-width="2" />
          <text x="792" y="55" fill="#10ff60" font-family="Consolas, monospace" font-size="13" font-weight="bold"
            text-anchor="middle">4. COMPROMISE</text>
          <text x="792" y="82" fill="#e8f7ee" font-family="sans-serif" font-size="12" text-anchor="middle">Account
            takeover or</text>
          <text x="792" y="102" fill="#9ec0ac" font-family="sans-serif" font-size="11" text-anchor="middle">financial
            loss</text>
        </svg>
        <p class="caption">Figure 1: Social engineering attack sequence for IS 111.</p>
      </div>
    </section>

    <section>
      <h2>Example: Spotting a Phishing Email</h2>
      <div class="cards">
        <div class="sample-mail">
          <div class="mail-top">
            <p><strong>From:</strong> IT Helpdesk &lt;<span class="bad">admin@univ-verify-alert.xyz</span>&gt;</p>
            <p><strong>Subject:</strong> <span class="bad">URGENT: Account Deletion in 2 Hours</span></p>
          </div>
          <p><span class="bad">Dear Student User,</span></p>
          <p>
            Irregular activity was found on your student account. Verify your password and OTP within
            <span class="bad">2 hours</span> or your account will be deleted.
          </p>
          <p>Confirm here: <span class="bad">http://tinyurl.com/campus-check</span></p>
        </div>

        <div class="card warning">
          <span class="mini-label">RED FLAGS TO WATCH FOR</span>
          <h3>Why This Email Is Fake</h3>
          <ul class="list">
            <li><strong>Suspicious Domain:</strong> Uses <code>.xyz</code> instead of an official <code>.edu.ph</code>
              domain.</li>
            <li><strong>Generic Greeting:</strong> Says "Dear Student User" instead of your real name.</li>
            <li><strong>Fake Deadline:</strong> Forces panic with a 2-hour threat so you click without thinking.</li>
            <li><strong>Shortened Link &amp; OTP Ask:</strong> Real IT staff never ask for passwords or OTP codes via
              links.</li>
          </ul>
        </div>
      </div>
    </section>

    <section>
      <h2>Common Online Scam Types</h2>
      <table>
        <thead>
          <tr>
            <th>Scam Type</th>
            <th>Channel</th>
            <th>Real-World Example</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Spear Phishing</strong></td>
            <td>Email</td>
            <td>Fake email pretending to be a professor requesting an urgent file download.</td>
          </tr>
          <tr>
            <td><strong>Smishing</strong></td>
            <td>SMS Text</td>
            <td>"Your parcel delivery failed. Update your address at [malicious-link]."</td>
          </tr>
          <tr>
            <td><strong>Vishing</strong></td>
            <td>Phone Call</td>
            <td>Caller claims to be bank support and asks for your One-Time PIN (OTP).</td>
          </tr>
          <tr>
            <td><strong>Fake Job / Task Scams</strong></td>
            <td>Social Media</td>
            <td>"Earn money liking videos!"asks for a deposit fee before releasing payouts.</td>
          </tr>
        </tbody>
      </table>
    </section>
  </main>

  <footer>
    <p>SYSTEM ALERT // ANTI-PHISHING & SCAM DEFENSE PROTOCOL • Topic 7: Phishing, Online Scams, and Social Engineering</p>
    <p class="members">Group Members: Horcerada, Queen Sabel | Tenio, King Joshua | Hermosura, Aleah Nicole</p>
  </footer>

</body>

</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Defense Guide | Phishing, Online Scams &amp; Social Engineering</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <div class="topbar">
      <a href="index.html" class="brand">CyberShield<span>_07</span></a>
      <nav aria-label="Main Navigation">
        <ul>
          <li><a href="index.html">Home</a></li>
          <li><a href="threats.html">Threats</a></li>
          <li><a href="defense.html" class="active">Defense</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <span class="tag">BEST PRACTICES &amp; REFERENCES</span>
      <h1>How to Protect Yourself Online</h1>
      <p>
        Follow the S.T.O.P. verification steps, review a real SMS spoofing case study, and check our 
        trusted cybersecurity references.
      </p>
    </section>

    <section>
      <h2>Tutorial: The S.T.O.P. Safety Method</h2>
      <div class="cards">
        <article class="card">
          <span class="mini-label">STEP 01 • SCRUTINIZE</span>
          <h3>Check the Sender &amp; Link</h3>
          <p>
            Inspect the full email address and hover over links to catch misspelled domains like 
            <code>gmai1.com</code> or strange extensions.
          </p>
        </article>

        <article class="card">
          <span class="mini-label">STEP 02 • TEST OFFICIALLY</span>
          <h3>Open Apps Directly</h3>
          <p>
            Never click links inside warning texts or emails. Open your official bank or school app 
            separately to check your account status.
          </p>
        </article>

        <article class="card">
          <span class="mini-label">STEP 03 • OBSERVE PRESSURE</span>
          <h3>Pause Before Acting</h3>
          <p>
            Scammers use threats or "too-good-to-be-true" prizes to rush you. Always pause when pressured 
            to act fast or keep secrets.
          </p>
        </article>

        <article class="card">
          <span class="mini-label">STEP 04 • PROTECT OTPS</span>
          <h3>Never Share Codes</h3>
          <p>
            Never share your password or One-Time PIN (OTP) with anyone no legitimate bank or school 
            staff will ever ask for it.
          </p>
        </article>
      </div>
    </section>

    <section>
      <h2>Case Example &amp; Emergency Steps</h2>
      <div class="cards">
        <div class="card warning">
          <span class="mini-label">CASE EXAMPLE</span>
          <h3>Spoofed E-Wallet Reward SMS</h3>
          <p>
            <strong>Incident:</strong> Users received a text inside their real e-wallet SMS thread claiming 
            points were expiring and linking to a fake login page.
          </p>
          <p>
            <strong>Lesson:</strong> Attackers can spoof SMS sender names. Always ignore links in text 
            messages and check rewards inside the official app.
          </p>
        </div>

        <div class="card">
          <span class="mini-label">EMERGENCY CHECKLIST</span>
          <h3>If You Clicked a Scam Link</h3>
          <ul class="list">
            <li>Disconnect Wi-Fi or mobile data immediately if a file downloaded.</li>
            <li>Change your password on a safe device and turn on Two-Factor Authentication (2FA).</li>
            <li>Contact your bank or e-wallet provider right away to secure your funds.</li>
            <li>Report the scam message to your school IT helpdesk or cybercrime hotline.</li>
          </ul>
        </div>
      </div>
    </section>

    <section>
      <h2>References &amp; Attribution</h2>
      <div class="card">
        <ul class="list">
          <li>
            Cybersecurity &amp; Infrastructure Security Agency (CISA): 
            <a class="ext-link" href="https://www.cisa.gov/secure-our-world/recognize-and-report-phishing" target="_blank" rel="noopener noreferrer">Recognize and Report Phishing</a>.
          </li>
          <li>
            National Institute of Standards and Technology (NIST): 
            <a class="ext-link" href="https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/phishing" target="_blank" rel="noopener noreferrer">Phishing Awareness Guidance</a>.
          </li>
          <li>
            Anti-Phishing Working Group (APWG): 
            <a class="ext-link" href="https://apwg.org/trendsreports/" target="_blank" rel="noopener noreferrer">Phishing Activity Trends Reports</a>.
          </li>
          <li>
            Original SVG flowchart and HTML5/CSS3 layout created by Horcerada, Queen Sabel; Tenio, King Joshua; and Hermosura, Aleah Nicole for IS 111.
          </li>
        </ul>
      </div>
    </section>
  </main>

  <footer>
    <p>SYSTEM ALERT // ANTI-PHISHING & SCAM DEFENSE PROTOCOL • Topic 7: Phishing, Online Scams, and Social Engineering</p>
    <p class="members">Group Members: Horcerada, Queen Sabel | Tenio, King Joshua | Hermosura, Aleah Nicole</p>
  </footer>

</body>
</html>
