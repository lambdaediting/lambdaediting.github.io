---
layout: default
title: Copy Editing
description: >-
  Sentence-level copy editing (also known as line editing) for fiction
  manuscripts, starting at $0.01/word. See pricing and sample edits.
permalink: /services/copy-editing/
redirect_from:
  - /line-editing
  - /line-editing/
---

<div class="page-hero">
  <div class="wrap">
    <h1>What Is Copy Editing?</h1>
    <p class="subtitle">Also known as line editing or sentence-level editing.</p>
  </div>
</div>

<div class="page-content">
  <p>Copy editing addresses sentence-level clean up of your writing after you've completed your own edits. Copy editing takes your draft and makes it sparkle by adjusting grammar, punctuation, word choice, sentence flow, and clarity. It also includes basic fact-checking and plot hole checking.</p>

  <p>I will provide compassionate and thorough copy editing for your finished fiction novel, consisting of one pass over the text. My editing will focus on:</p>

  <ul>
    <li>Smoothing out sentences while retaining your own unique voice</li>
    <li>Fixing punctuation and grammar to improve readability</li>
    <li>Adjusting sentence or paragraph structure for clarity</li>
    <li>Eliminating overused words or redundancy, checking for word misuse, and providing word synonyms where needed</li>
    <li>Basic story and plot hole checking</li>
    <li>Basic fact-checking</li>
  </ul>

  <p>I will never use automated software or AI to check your work. Your novel will be carefully and personally read with attention to detail. I want your novel to be the best it can possibly be!</p>

  <p>I am happy to complete a sample copy edit of 1000 words prior to booking your project so you can see if my style is a good fit for you. If you have additional questions, please check the <a href="{{ '/faq/' | relative_url }}">FAQ</a>. They may be answered there!</p>

  <p>Want to see examples of my copy editing? Check out the samples below.</p>

  <div class="examples">
    <a class="btn" href="{{ '/assets/files/example-copy-edit-1.pdf' | relative_url }}" target="_blank" rel="noopener">Example Copy Edit 1</a>
    <a class="btn" href="{{ '/assets/files/example-copy-edit-2.pdf' | relative_url }}" target="_blank" rel="noopener">Example Copy Edit 2</a>
  </div>

  <h2>Copy Editing Pricing</h2>

  <div class="pricing-box">
    <p>My copy editing service is within the range of $0.01 &ndash; $0.025 per word. Most projects end up on the lower end of the range, although if your manuscript needs extra attention, I might quote you on the higher end of the range. You will receive your manuscript with all changes tracked. Although I don't provide high-level editorial commentary for copy edits, I will point out major issues, plot holes, and inconsistencies as comments. My copy editing service is one pass over the text only.</p>

    <p>Upon booking, a 20% deposit will be required for projects over $150. Full payment will be required before you receive the edited manuscript. Standard billing is done through PayPal invoices. If you have scheduling or payment questions, please check the <a href="{{ '/faq/' | relative_url }}">FAQ</a>. They may be answered there!</p>
  </div>

  <div class="book-cta">
    <h2>Ready to Book a Project?</h2>
    <p>Send an email to <a href="mailto:{{ site.email }}">{{ site.email }}</a> to inquire about my availability and see if I'd be a good fit for you!</p>
  </div>

  <div class="service-crosslink">
    <p>Interested in another service? Take a look at <a href="{{ '/services/proofreading/' | relative_url }}">proofreading</a> or <a href="{{ '/services/beta-reading/' | relative_url }}">beta reading</a>.</p>
  </div>
</div>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "serviceType": "Copy Editing",
  "name": "Copy Editing",
  "alternateName": ["Line Editing", "Sentence-Level Editing"],
  "description": {{ page.description | jsonify }},
  "url": {{ page.url | absolute_url | jsonify }},
  "provider": {
    "@type": "Person",
    "name": "{{ site.author }}",
    "url": "{{ '/' | absolute_url }}"
  },
  "areaServed": "Worldwide",
  "offers": {
    "@type": "Offer",
    "priceCurrency": "USD",
    "priceSpecification": {
      "@type": "UnitPriceSpecification",
      "minPrice": 0.01,
      "maxPrice": 0.025,
      "priceCurrency": "USD",
      "unitText": "per word"
    }
  }
}
</script>

