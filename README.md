<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Tarring Club — Est. 1907</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --cream: #F5F0E8;
    --dark: #1A1812;
    --gold: #C8953A;
    --gold-light: #E8B85A;
    --rust: #8B3A2A;
    --warm-gray: #6B6456;
    --off-white: #FAF7F2;
    --green: #2A4A32;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--cream);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.2rem 3rem;
    background: rgba(26,24,18,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(200,149,58,0.2);
  }

  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-weight: 700;
    font-size: 1.1rem;
    letter-spacing: 0.08em;
    color: var(--gold);
    text-decoration: none;
  }

  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }

  .nav-links a {
    font-size: 0.78rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--cream);
    text-decoration: none;
    opacity: 0.75;
    transition: opacity 0.2s, color 0.2s;
  }

  .nav-links a:hover { opacity: 1; color: var(--gold); }

  .nav-cta {
    font-size: 0.75rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    background: var(--gold);
    color: var(--dark);
    padding: 0.6rem 1.4rem;
    text-decoration: none;
    font-weight: 500;
    transition: background 0.2s;
  }

  .nav-cta:hover { background: var(--gold-light); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    padding: 10rem 3rem 5rem 5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
    z-index: 2;
  }

  .hero-tag {
    font-size: 0.7rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  .hero-tag::before {
    content: '';
    display: block;
    width: 2rem;
    height: 1px;
    background: var(--gold);
  }

  h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 6vw, 5.5rem);
    font-weight: 900;
    line-height: 1.0;
    color: var(--off-white);
    margin-bottom: 1.8rem;
  }

  h1 em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-sub {
    font-size: 1rem;
    line-height: 1.7;
    color: rgba(245,240,232,0.65);
    max-width: 420px;
    margin-bottom: 3rem;
  }

  .hero-actions {
    display: flex;
    gap: 1.2rem;
    align-items: center;
  }

  .btn-primary {
    background: var(--gold);
    color: var(--dark);
    padding: 1rem 2.2rem;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    text-decoration: none;
    transition: background 0.2s, transform 0.15s;
    display: inline-block;
  }

  .btn-primary:hover { background: var(--gold-light); transform: translateY(-1px); }

  .btn-ghost {
    font-size: 0.8rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--cream);
    text-decoration: none;
    opacity: 0.6;
    border-bottom: 1px solid rgba(245,240,232,0.3);
    padding-bottom: 2px;
    transition: opacity 0.2s;
  }

  .btn-ghost:hover { opacity: 1; }

  .hero-right {
    position: relative;
    overflow: hidden;
  }

  .hero-img-wrap {
    position: absolute;
    inset: 0;
  }

  .hero-img-wrap img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: brightness(0.55) saturate(0.7);
  }

  .hero-img-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg, var(--dark) 0%, transparent 40%);
  }

  .hero-year-badge {
    position: absolute;
    bottom: 3rem;
    right: 3rem;
    width: 110px;
    height: 110px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 3;
    background: rgba(26,24,18,0.8);
  }

  .hero-year-badge .year {
    font-family: 'Playfair Display', serif;
    font-size: 1.6rem;
    font-weight: 700;
    color: var(--gold);
    line-height: 1;
  }

  .hero-year-badge .est {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(245,240,232,0.5);
    margin-top: 0.2rem;
  }

  /* ── STRIP ── */
  .strip {
    background: var(--gold);
    color: var(--dark);
    padding: 1rem 5rem;
    display: flex;
    gap: 3rem;
    align-items: center;
    overflow: hidden;
  }

  .strip-item {
    display: flex;
    gap: 0.5rem;
    align-items: center;
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    white-space: nowrap;
  }

  .strip-dot {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: var(--rust);
    flex-shrink: 0;
  }

  /* ── ABOUT ── */
  .about {
    padding: 8rem 5rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
    background: var(--dark);
  }

  .section-label {
    font-size: 0.68rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.2rem;
  }

  h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 700;
    line-height: 1.15;
    color: var(--off-white);
    margin-bottom: 1.5rem;
  }

  .body-text {
    font-size: 0.98rem;
    line-height: 1.85;
    color: rgba(245,240,232,0.65);
    margin-bottom: 1.2rem;
  }

  .about-img-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 200px 200px;
    gap: 1rem;
  }

  .about-img-grid img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: saturate(0.6) brightness(0.8);
    transition: filter 0.4s;
  }

  .about-img-grid img:hover { filter: saturate(0.9) brightness(0.95); }

  .about-img-grid img:first-child {
    grid-column: 1 / 3;
    grid-row: 1;
  }

  /* ── HOURS SECTION ── */
  .hours-section {
    background: #141210;
    padding: 6rem 5rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: start;
  }

  .hours-table {
    margin-top: 2rem;
  }

  .hours-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 0;
    border-bottom: 1px solid rgba(200,149,58,0.15);
  }

  .hours-row:first-child { border-top: 1px solid rgba(200,149,58,0.15); }

  .hours-day {
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: rgba(245,240,232,0.5);
  }

  .hours-time {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--cream);
  }

  .what-we-offer {
    margin-top: 2rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.8rem;
  }

  .offer-pill {
    background: rgba(200,149,58,0.1);
    border: 1px solid rgba(200,149,58,0.25);
    color: var(--gold-light);
    padding: 0.5rem 1rem;
    font-size: 0.75rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    text-align: center;
  }

  /* ── REVIEWS ── */
  .reviews {
    background: var(--green);
    padding: 7rem 5rem;
  }

  .reviews-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 3rem;
  }

  .review-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    padding: 2rem;
    position: relative;
  }

  .review-card::before {
    content: '"';
    font-family: 'Playfair Display', serif;
    font-size: 6rem;
    line-height: 1;
    color: rgba(200,149,58,0.2);
    position: absolute;
    top: -0.5rem;
    left: 1.2rem;
  }

  .review-text {
    font-size: 0.95rem;
    line-height: 1.8;
    color: rgba(245,240,232,0.8);
    position: relative;
    z-index: 1;
    margin-bottom: 1.5rem;
  }

  .review-author {
    font-size: 0.75rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--gold);
  }

  /* ── CHARITY ── */
  .charity {
    background: var(--dark);
    padding: 7rem 5rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
  }

  .charity-stat {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3.5rem, 7vw, 6rem);
    font-weight: 900;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 0.5rem;
  }

  .charity-stat span {
    font-size: 0.4em;
    vertical-align: super;
    color: var(--gold-light);
  }

  /* ── CONTACT / LOCATION ── */
  .contact-section {
    background: #0E0D0B;
    padding: 7rem 5rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
  }

  .contact-info {
    display: flex;
    flex-direction: column;
    gap: 2rem;
    margin-top: 2rem;
  }

  .contact-item {
    display: flex;
    gap: 1.2rem;
    align-items: flex-start;
  }

  .contact-icon {
    width: 36px;
    height: 36px;
    border: 1px solid rgba(200,149,58,0.4);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .contact-icon svg {
    width: 16px;
    height: 16px;
    stroke: var(--gold);
    fill: none;
    stroke-width: 1.5;
  }

  .contact-label {
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 0.3rem;
  }

  .contact-value {
    font-size: 0.9rem;
    color: rgba(245,240,232,0.75);
    line-height: 1.5;
  }

  .contact-form {
    margin-top: 2rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .contact-form input,
  .contact-form textarea {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(200,149,58,0.2);
    color: var(--cream);
    padding: 0.9rem 1.1rem;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.9rem;
    font-weight: 300;
    outline: none;
    transition: border-color 0.2s;
    resize: none;
  }

  .contact-form input::placeholder,
  .contact-form textarea::placeholder {
    color: rgba(245,240,232,0.3);
    letter-spacing: 0.05em;
    font-size: 0.8rem;
  }

  .contact-form input:focus,
  .contact-form textarea:focus {
    border-color: var(--gold);
  }

  .contact-form textarea { min-height: 120px; }

  .submit-btn {
    background: var(--gold);
    color: var(--dark);
    border: none;
    padding: 1rem 2rem;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.78rem;
    font-weight: 500;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    cursor: pointer;
    align-self: flex-start;
    transition: background 0.2s;
  }

  .submit-btn:hover { background: var(--gold-light); }

  /* ── MAP PLACEHOLDER ── */
  .map-embed {
    margin-top: 2rem;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(200,149,58,0.15);
    height: 200px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    gap: 0.5rem;
  }

  .map-embed a {
    font-size: 0.75rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--gold);
    text-decoration: none;
    border-bottom: 1px solid rgba(200,149,58,0.4);
    padding-bottom: 2px;
  }

  .map-pin-text {
    font-size: 0.7rem;
    color: rgba(245,240,232,0.4);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  /* ── FOOTER ── */
  footer {
    background: #0A0907;
    padding: 3rem 5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px solid rgba(200,149,58,0.15);
  }

  .footer-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.2rem;
    font-weight: 700;
    color: var(--gold);
  }

  .footer-meta {
    font-size: 0.72rem;
    color: rgba(245,240,232,0.3);
    letter-spacing: 0.08em;
    text-align: center;
  }

  .footer-links {
    display: flex;
    gap: 1.5rem;
  }

  .footer-links a {
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: rgba(245,240,232,0.4);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-links a:hover { color: var(--gold); }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .hero-left > * {
    opacity: 0;
    animation: fadeUp 0.8s forwards;
  }

  .hero-left .hero-tag    { animation-delay: 0.1s; }
  .hero-left h1           { animation-delay: 0.25s; }
  .hero-left .hero-sub    { animation-delay: 0.4s; }
  .hero-left .hero-actions{ animation-delay: 0.55s; }

  /* ── MOBILE ── */
  @media (max-width: 900px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    .hero { grid-template-columns: 1fr; min-height: auto; }
    .hero-left { padding: 8rem 2rem 3rem; }
    .hero-right { height: 50vw; }
    .strip { padding: 1rem 2rem; flex-wrap: wrap; gap: 1rem; }
    .about, .hours-section, .charity, .contact-section, .reviews { padding: 4rem 2rem; grid-template-columns: 1fr; gap: 3rem; }
    .reviews-grid { grid-template-columns: 1fr; }
    footer { flex-direction: column; gap: 1.5rem; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">The Tarring Club</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#hours">Hours</a></li>
    <li><a href="#reviews">Reviews</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Become a Member</a>
</nav>

<!-- HERO -->
<section class="hero" id="top">
  <div class="hero-left">
    <p class="hero-tag">Worthing's Finest Social Club</p>
    <h1>Since <em>1907,</em><br>the heart of<br>Worthing.</h1>
    <p class="hero-sub">A CIU-affiliated sports and social club on Pavilion Road — live music, sport on the big screens, great drinks, and even better company.</p>
    <div class="hero-actions">
      <a href="#contact" class="btn-primary">Become a Member</a>
      <a href="#about" class="btn-ghost">Learn More</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-img-wrap">
      <img src="https://www.thetarringclub.co.uk/wp-content/uploads/2019/12/The-Tarring-Club.jpg" alt="The Tarring Club building">
      <div class="hero-img-overlay"></div>
    </div>
    <div class="hero-year-badge">
      <span class="year">1907</span>
      <span class="est">Est.</span>
    </div>
  </div>
</section>

<!-- STRIP -->
<div class="strip">
  <div class="strip-item"><span class="strip-dot"></span> Live Music Nights</div>
  <div class="strip-item"><span class="strip-dot"></span> Sky Sports &amp; TNT Sports</div>
  <div class="strip-item"><span class="strip-dot"></span> Pool &amp; Darts</div>
  <div class="strip-item"><span class="strip-dot"></span> Bingo &amp; Raffles</div>
  <div class="strip-item"><span class="strip-dot"></span> Discounted Drinks</div>
  <div class="strip-item"><span class="strip-dot"></span> CIU Affiliated</div>
  <div class="strip-item"><span class="strip-dot"></span> Over £49,500 Raised for Charity</div>
</div>

<!-- ABOUT -->
<section class="about" id="about">
  <div>
    <p class="section-label">Our Story</p>
    <h2>A Worthing institution since before the First World War.</h2>
    <p class="body-text">Established in 1907, The Tarring Club has been a cornerstone of community life in Worthing for over a century. We're a members' sports and social club affiliated with the CIU, welcoming all.</p>
    <p class="body-text">You'll find us on the corner of Pavilion Road, sitting conveniently between Worthing and West Worthing stations. Walk in as a stranger, leave as a regular.</p>
    <a href="#contact" class="btn-primary" style="margin-top: 1.5rem; display: inline-block;">Join Today</a>
  </div>
  <div class="about-img-grid">
    <img src="https://www.thetarringclub.co.uk/wp-content/uploads/2019/12/Corner-of-The-Tarring-Club.jpg" alt="Corner of The Tarring Club">
    <img src="https://www.thetarringclub.co.uk/wp-content/uploads/2019/12/Guinness-Served-at-The-Tarring-Club.jpg" alt="Guinness at The Tarring Club">
    <img src="https://www.thetarringclub.co.uk/wp-content/uploads/2019/12/Contact-The-Tarring-Club.jpg" alt="Inside The Tarring Club">
  </div>
</section>

<!-- HOURS & OFFER -->
<section class="hours-section" id="hours">
  <div>
    <p class="section-label">Opening Hours</p>
    <h2>We're open most of the week.</h2>
    <div class="hours-table">
      <div class="hours-row">
        <span class="hours-day">Monday – Thursday</span>
        <span class="hours-time">5pm – 11pm</span>
      </div>
      <div class="hours-row">
        <span class="hours-day">Friday</span>
        <span class="hours-time">2pm – Midnight</span>
      </div>
      <div class="hours-row">
        <span class="hours-day">Saturday</span>
        <span class="hours-time">12pm – Midnight</span>
      </div>
      <div class="hours-row">
        <span class="hours-day">Sunday</span>
        <span class="hours-time">12pm – 10pm</span>
      </div>
    </div>
  </div>
  <div>
    <p class="section-label">What We Offer</p>
    <h2>Something for everyone.</h2>
    <div class="what-we-offer">
      <div class="offer-pill">Live Music</div>
      <div class="offer-pill">Sky Sports</div>
      <div class="offer-pill">TNT Sports</div>
      <div class="offer-pill">Pool Tables</div>
      <div class="offer-pill">Darts</div>
      <div class="offer-pill">Bingo</div>
      <div class="offer-pill">Raffles</div>
      <div class="offer-pill">Members Bar</div>
    </div>
  </div>
</section>

<!-- REVIEWS -->
<section class="reviews" id="reviews">
  <p class="section-label">What Members Say</p>
  <h2>Don't just take our word for it.</h2>
  <div class="reviews-grid">
    <div class="review-card">
      <p class="review-text">A very good club, very clean and the staff and members are really friendly. You won't find a better club anywhere. Join and I can assure you will be quite happy. Cheaper than most other clubs too.</p>
      <p class="review-author">Tony Burgess — Member, Facebook Review</p>
    </div>
    <div class="review-card">
      <p class="review-text">Great act tonight — thank you Sue for booking Mark Bowls. Look forward to hearing him again at The Tarring Club. We all enjoyed the music so much.</p>
      <p class="review-author">Irene Leach — Member, Google Review</p>
    </div>
  </div>
</section>

<!-- CHARITY -->
<section class="charity">
  <div>
    <p class="section-label">Fundraising</p>
    <div class="charity-stat"><span>£</span>49,548</div>
    <h2>Raised for St Barnabas since 1997.</h2>
    <p class="body-text">We've been proudly fundraising for St Barnabas Hospice for over 25 years — a testament to the generosity of our members and the spirit of this club.</p>
  </div>
  <div>
    <img src="https://www.thetarringclub.co.uk/wp-content/uploads/2019/12/The-Tarring-Club.jpg" alt="The Tarring Club" style="width:100%; filter: brightness(0.6) saturate(0.5);">
  </div>
</section>

<!-- CONTACT -->
<section class="contact-section" id="contact">
  <div>
    <p class="section-label">Find Us</p>
    <h2>Come in and see us.</h2>
    <div class="contact-info">
      <div class="contact-item">
        <div class="contact-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
        </div>
        <div>
          <p class="contact-label">Address</p>
          <p class="contact-value">118–122 Pavilion Road<br>Worthing, West Sussex<br>BN14 7EL</p>
        </div>
      </div>
      <div class="contact-item">
        <div class="contact-icon">
          <svg viewBox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
        </div>
        <div>
          <p class="contact-label">Phone</p>
          <p class="contact-value"><a href="tel:01903238608" style="color: inherit; text-decoration: none;">01903 238608</a></p>
        </div>
      </div>
      <div class="contact-item">
        <div class="contact-icon">
          <svg viewBox="0 0 24 24"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>
        </div>
        <div>
          <p class="contact-label">Email</p>
          <p class="contact-value"><a href="mailto:thetarringclub1@yahoo.co.uk" style="color: inherit; text-decoration: none;">thetarringclub1@yahoo.co.uk</a></p>
        </div>
      </div>
    </div>
    <div class="map-embed">
      <p class="map-pin-text">118–122 Pavilion Road, Worthing</p>
      <a href="https://maps.google.com/?q=118+Pavilion+Road+Worthing+BN14+7EL" target="_blank">Open in Google Maps →</a>
    </div>
  </div>
  <div>
    <p class="section-label">Get in Touch</p>
    <h2>Send us a message.</h2>
    <div class="contact-form">
      <input type="text" placeholder="Your name">
      <input type="email" placeholder="Email address">
      <textarea placeholder="Your message"></textarea>
      <button class="submit-btn">Send Message</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">The Tarring Club</div>
  <p class="footer-meta">© 2026 The Tarring Club · Est. 1907 · CIU Affiliated · Worthing, West Sussex</p>
  <div class="footer-links">
    <a href="#">Privacy Policy</a>
    <a href="#">Cookies</a>
    <a href="#">T&amp;Cs</a>
    <a href="https://www.facebook.com/thetarringclub" target="_blank">Facebook</a>
  </div>
</footer>

</body>
</html>
