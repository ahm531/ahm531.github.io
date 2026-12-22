---
layout: default
title: Contact
description: Get in touch with Ahmed E. Mansour about collaborations, speaking invitations, training, or questions about his work.
permalink: /contact.html
---

<section id="contact">
  <div class="contact-header">
    <h1>Let’s connect</h1>
    <p class="intro">Have a question about my work, an idea for a collaboration, or an invitation to speak or deliver training? I’d be happy to hear from you.</p>
  </div>

  <div class="cards">
    <a class="card email" href="mailto:ahm531@proton.me">
      <span class="contact-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" focusable="false">
          <rect x="3" y="5" width="18" height="14" rx="2" />
          <path d="m3 7 9 6 9-6" />
        </svg>
      </span>
      <div class="card-copy">
        <h3>Email</h3>
        <p>For questions, collaborations, and invitations.</p>
      </div>
    </a>

    <a class="card linkedin" href="https://linkedin.com/in/ahm531" target="_blank" rel="noopener">
      <span class="contact-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" focusable="false">
          <rect x="3" y="3" width="18" height="18" rx="3" />
          <path d="M7.5 10v7M11 17v-7m0 3a3 3 0 0 1 6 0v4" />
          <circle cx="7.5" cy="7" r="0.5" />
        </svg>
      </span>
      <div class="card-copy">
        <h3>LinkedIn</h3>
        <p>Connect professionally and follow my work.</p>
      </div>
    </a>

    <a class="card discord" href="https://discord.com/invite/Gyzx3ukUw8" target="_blank" rel="noopener">
      <span class="contact-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" focusable="false">
          <path d="M21 11a2 2 0 0 1-2 2h-7l-4 4V5a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2Z" />
          <path d="M5 8H4a2 2 0 0 0-2 2v7a2 2 0 0 0 2 2h2l4 3v-3h4a2 2 0 0 0 2-2" />
        </svg>
      </span>
      <div class="card-copy">
        <h3>Discord</h3>
        <p>Join the NOMAD community and take part in the conversation.</p>
      </div>
    </a>
  </div>

  <p class="contact-location">
    Based at Humboldt-Universität zu Berlin, Germany.<br />
    <a href="https://maps.google.com/maps?q=Zum+Gro%C3%9Fen+Windkanal+2,+12489+Berlin,+Germany" target="_blank" rel="noopener">Office location <span aria-hidden="true">↗</span></a>
  </p>
</section>

<style>
  body {
    margin: 0;
    font-family: 'Open Sans', sans-serif;
    background: #f5f7fa;
    color: #333;
  }

  #contact {
    padding: 3rem 2rem;
    max-width: 960px;
    margin: 0 auto;
  }

  .contact-header {
    text-align: center;
    max-width: 640px;
    margin: 0 auto 2rem;
  }

  #contact h1 {
    font-family: 'Oswald', sans-serif;
    font-size: 2.5rem;
    margin-bottom: 0.35rem;
  }

  #contact p.intro {
    margin-bottom: 0;
    color: #555;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    justify-content: center;
    gap: 0.9rem;
    max-width: 900px;
    margin: 0 auto;
  }

  .card {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    gap: 1.1rem;
    background: #fff;
    border-radius: 24px;
    border: 1px solid rgba(15, 23, 42, 0.08);
    box-shadow: 0 10px 24px rgba(15, 23, 42, 0.08);
    min-height: 96px;
    padding: 1rem 1.2rem;
    text-align: center;
    text-decoration: none;
    color: inherit;
    transition: transform .2s, box-shadow .2s;
  }

  .card:hover {
    transform: translateY(-4px);
    box-shadow: 0 16px 30px rgba(15, 23, 42, 0.12);
  }

  .contact-icon {
    width: 32px;
    height: 32px;
    display: grid;
    place-items: center;
    flex: 0 0 32px;
    color: #475569;
  }

  .contact-icon svg {
    width: 100%;
    height: 100%;
    display: block;
    fill: none;
    stroke: currentColor;
    stroke-width: 1.7;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .card-copy {
    min-width: 0;
    width: 100%;
  }

  .card h3 {
    margin: 0 0 0.2rem;
    font-size: 1.08rem;
  }

  .card-copy p {
    margin: 0;
    color: #475569;
    font-size: 0.9rem;
    line-height: 1.6;
  }

  .contact-location {
    margin-top: 2rem;
    color: #64748b;
    text-align: center;
    font-size: 0.9rem;
    line-height: 1.8;
  }

  .contact-location a {
    color: #0f766e;
    text-underline-offset: 0.2em;
  }

  @media (max-width: 720px) {
    #contact {
      padding: 1.5rem 1rem;
    }

    .cards {
      gap: 0.5rem;
      max-width: none;
    }

    .card {
      gap: 0.5rem;
      padding: 0.75rem 0.25rem;
      border-radius: 16px;
    }

    .contact-icon {
      width: 28px;
      height: 28px;
      flex-basis: 28px;
    }

    .card h3 {
      font-size: 0.9rem;
    }

    .card-copy p {
      font-size: 0.75rem;
    }
  }
</style>
