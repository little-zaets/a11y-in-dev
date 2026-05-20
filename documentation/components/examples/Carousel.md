# Carousel - Code Examples

Canonical good and bad HTML code examples for the Carousel component. See [`../Carousel.md`](../Carousel.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

**How to read this file:** **Good Examples** show recommended patterns; **Bad Examples** show common mistakes and what to avoid.

## Good Examples

**Non-rotating carousel with previous and next buttons**

This carousel does not auto-rotate. The container is named by a visible heading, slides are grouped and named, inactive slides are hidden, and the slide set uses a polite live region for user-requested slide changes.

```html
<section aria-labelledby="featured-products-heading" aria-roledescription="carousel">
  <h2 id="featured-products-heading">Featured products</h2>

  <div>
    <button type="button" aria-controls="featured-product-slides">
      Previous slide
    </button>
    <button type="button" aria-controls="featured-product-slides">
      Next slide
    </button>
  </div>

  <div id="featured-product-slides" aria-live="polite" aria-atomic="false">
    <article
      role="group"
      aria-roledescription="slide"
      aria-labelledby="featured-product-1-title"
    >
      <h3 id="featured-product-1-title">Noise-canceling headphones</h3>
      <img src="/images/headphones.jpg" alt="Black wireless headphones">
      <p>Wireless headphones with active noise cancellation.</p>
    </article>

    <article
      role="group"
      aria-roledescription="slide"
      aria-labelledby="featured-product-2-title"
      hidden
    >
      <h3 id="featured-product-2-title">Travel speaker</h3>
      <img src="/images/speaker.jpg" alt="Compact blue speaker">
      <p>A water-resistant speaker for small rooms and travel.</p>
    </article>
  </div>
</section>
```

**Auto-rotating carousel with a visible rotation control**

When auto-rotation exists, the rotation control is first in the carousel tab sequence. The slide set uses `aria-live="off"` while rotation is running so automatic changes do not repeatedly interrupt screen reader users.

```html
<section aria-labelledby="events-heading" aria-roledescription="carousel">
  <h2 id="events-heading">Upcoming events</h2>

  <button type="button" aria-controls="event-slides">
    Stop slide rotation
  </button>
  <button type="button" aria-controls="event-slides">
    Previous slide
  </button>
  <button type="button" aria-controls="event-slides">
    Next slide
  </button>

  <div id="event-slides" aria-live="off" aria-atomic="false">
    <article role="group" aria-roledescription="slide" aria-label="1 of 3">
      <h3>Accessibility workshop</h3>
      <p>Tuesday at 10:00 AM.</p>
    </article>

    <article role="group" aria-roledescription="slide" aria-label="2 of 3" hidden>
      <h3>Design systems meetup</h3>
      <p>Thursday at 4:00 PM.</p>
    </article>

    <article role="group" aria-roledescription="slide" aria-label="3 of 3" hidden>
      <h3>QA office hours</h3>
      <p>Friday at noon.</p>
    </article>
  </div>
</section>
```

**Tabbed carousel picker**

A tabbed carousel uses the Tabs pattern for direct slide selection. Only the selected tab is in the page tab sequence, and each tab controls its associated tab panel.

```html
<section aria-labelledby="case-studies-heading" aria-roledescription="carousel">
  <h2 id="case-studies-heading">Case studies</h2>

  <button type="button" aria-controls="case-study-panels">
    Previous slide
  </button>
  <button type="button" aria-controls="case-study-panels">
    Next slide
  </button>

  <div role="tablist" aria-label="Choose slide to display">
    <button
      type="button"
      id="case-study-tab-1"
      role="tab"
      aria-selected="true"
      aria-controls="case-study-panel-1"
    >
      Retail
    </button>
    <button
      type="button"
      id="case-study-tab-2"
      role="tab"
      aria-selected="false"
      aria-controls="case-study-panel-2"
      tabindex="-1"
    >
      Healthcare
    </button>
  </div>

  <div id="case-study-panels" aria-live="polite" aria-atomic="false">
    <article
      id="case-study-panel-1"
      role="tabpanel"
      aria-labelledby="case-study-tab-1"
    >
      <h3>Retail checkout redesign</h3>
      <p>Checkout completion improved after form labels and errors were clarified.</p>
    </article>

    <article
      id="case-study-panel-2"
      role="tabpanel"
      aria-labelledby="case-study-tab-2"
      hidden
    >
      <h3>Healthcare portal audit</h3>
      <p>Patient task flows became easier to complete with keyboard and screen reader testing.</p>
    </article>
  </div>
</section>
```

## Bad Examples

**Auto-rotating carousel with no stop control**

An auto-rotating carousel must provide a visible control that can stop and restart rotation. Without that control, users cannot pause moving or updating content.

```html
<!-- Bad: automatic rotation with no pause/stop control -->
<section aria-label="Promotions" aria-roledescription="carousel">
  <div class="slides" data-auto-rotate="true">
    <article>
      <h3>Flash sale</h3>
      <p>Today only.</p>
    </article>
    <article hidden>
      <h3>Free shipping</h3>
      <p>Orders over $50.</p>
    </article>
  </div>
</section>
```

**Unlabeled icon-only controls and unnamed slides**

Arrow glyphs and dots do not provide useful accessible names by themselves. Controls must describe their actions, and slides must expose names or positions.

```html
<!-- Bad: controls and slides do not have useful accessible names -->
<div role="group" aria-roledescription="carousel">
  <button type="button">&lt;</button>
  <button type="button">&gt;</button>

  <div>
    <div role="group" aria-roledescription="slide">
      <img src="/images/phone.jpg" alt="Phone">
    </div>
    <div role="group" aria-roledescription="slide" hidden>
      <img src="/images/watch.jpg" alt="Watch">
    </div>
  </div>
</div>
```

**Inactive slides only moved off screen**

Moving inactive slides off screen leaves their content available to assistive technologies even when the slide is not visually displayed.

```html
<!-- Bad: inactive slide content remains exposed -->
<section aria-label="Testimonials" aria-roledescription="carousel">
  <div>
    <blockquote role="group" aria-roledescription="slide" aria-label="1 of 2">
      "Support answered in minutes."
    </blockquote>
    <blockquote
      role="group"
      aria-roledescription="slide"
      aria-label="2 of 2"
      class="visually-offscreen"
    >
      "Setup was simple."
    </blockquote>
  </div>
</section>
```

**Slide picker dots with no names or current state**

Dots used as picker buttons need names that identify the target slide. The picker for the current slide also needs a programmatic state.

```html
<!-- Bad: unlabeled picker buttons and no current state -->
<div role="group" aria-roledescription="carousel" aria-label="Customer stories">
  <div role="group" aria-label="Choose slide to display">
    <button type="button"></button>
    <button type="button"></button>
    <button type="button"></button>
  </div>
</div>
```

