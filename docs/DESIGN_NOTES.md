# Design Notes — StudentHousingHub Baguio

## 1. Target Audience

College students looking for boarding houses, bedspaces, or solo rooms near **SLU**, **UC**, **UB**, and **UP Baguio**, plus local landlords posting unit details. Most student visitors browse on phones between classes or while commuting, often comparing rent, curfew rules, water supply, and walking distance for the first time. Landlords mostly use desktop or mobile forms to list rooms, house rules, and photos.

## 2. Persuasive Goal & Elements

- **Persuasive goal:** Get students to compare rules, commute reality, and listing details *before* sending a reservation fee or deposit.
- **Visitor benefit:** Fewer wasted trips up steep streets and lower risk of surprise restrictions or deposit scams.
- **Persuasive elements used:**
  1. **Reduction:** Multi-filter search in `rooms.html` narrows listings by budget, campus, and rules instead of scrolling chat threads.
  2. **Tunneling:** The 3-step bar (`ol.approval-steps`) in `register-property.html` and `verify.html` breaks submission into clear stages.
  3. **Tailoring & self-monitoring:** Viewing checklists and FAQ filters (`support.html`) let renters check dealbreakers at their own pace.
- **Action CTAs & restraint:** Action links appear across `index.html`, `rooms.html`, and `verify.html` without countdown timers, fake scarcity ("1 slot left"), or claims of city-hall endorsement.

## 3. Accessibility Findings (POUR)

- **Perceivable:** High-contrast dark green (`#084726`) and white pairings keep primary actions readable, while a few secondary rules in `style.css` (footer links, `.field-hint`, `.page-verify .subtitle`) dipped below `16px` and need a size bump.
- **Operable:** Header links expose `:focus-visible` states and `aria-current="page"`, and `<select required>` dropdowns in `register-property.html` now start with empty-value placeholders so keyboard users do not skip them by accident.
- **Understandable:** Replacing `<div class="approval-steps" aria-label="...">` with `<ol>` fixed an invalid ARIA label; footer headings jumping from `<h2>` to `<h4>` flagged a skipped heading level on some pages.
- **Robust:** Merging page stylesheets into one `style.css` with `body` page classes removed selector collisions, and running the W3C Nu Html Checker caught form and structure issues early.

## 4. Design Trade-offs

1. **Single `style.css` vs. per-page stylesheets:** Per-page files felt easier while building, but broke consistency and missed the single-stylesheet rule. Merging into `style.css` added `.page-*` prefixes, yet made shared header, footer, and `@media` maintenance predictable.
2. **Client-side prototype vs. live backend:** Storing room data and form flows in front-end JavaScript (`rooms.js`, `verify.js`, `register-property.js`, `support.js`) keeps GitHub Pages hosting simple and free, at the cost of no persistent database, real file storage, or live admin approval.

## 5. Ethical Consideration

Housing posts involve money, personal IDs, and student safety. Collecting business permits or valid IDs in a front-end demo must not imply real encryption, legal verification, or Baguio City Hall approval. Copy should state plainly that this is a student prototype, avoid pressuring renters, and remind users never to pay before inspecting a unit and verifying who owns or manages it.

## 6. Credits

- **Author & design direction:** Pasking, Dreavy from IDA - 2. The project concept, page layout, color palette, and selected assets are my own.
- **AI assistance:** AI tools helped draft, refactor, and debug parts of the HTML, CSS, JavaScript, and documentation; I reviewed, edited, and tested what went into the final site.
- **Fonts:** System UI stack (`"Segoe UI", Tahoma, Geneva, Verdana, sans-serif`) in `style.css` — no external font files loaded.
- **Images & media:** 

**About Us**
-(https://share.google/MmoPtiBspfExsuTuE)
-(https://share.google/zQvi4gtf70qiKTWSG)
-(https://share.google/k32FwiHWtCkYLcQXS)

**Listing 1: Private Attic Room**
- [Main photo](https://share.google/MCg2u1RHqkVQzV0zD)
- [Bathroom](https://share.google/sAxaVitvJ79dCoVlZ)
- [Living Space](https://www.marthastewart.com/attic-room-ideas-8605814)
- [Study Area](https://www.marthastewart.com/attic-room-ideas-8605814)

**Listing 2: (Barkada Unit)**
- [Virtual tour](https://housing.osu.edu/hms/roomsearch/vr360?roomtype=658) (Pics 1–4: same source)

**Listing 3: Male Bedspace Slots Available**
- [Main photo](https://share.google/YrMXmu3UNRcENsz5E)
- [Living Room](https://www.facebook.com/photo?fbid=122296956350144965&set=pcb.2140119293288251)
- [Kitchen](https://www.facebook.com/photo?fbid=122296956368144965&set=pcb.2140119293288251)
- [Yard](https://www.facebook.com/photo/?fbid=122296956392144965&set=pcb.2140119293288251)

**Listing 4: Solo Studio Apartment Unit**
- [Main photo](https://share.google/QYxUepXJzhf0MYQvO)
- [Pics 1–4](https://www.agoda.com/a-cozy-homely-studio-type-unit-in-it-park-cebu/hotel/cebu-ph.html?cid=1844104&ds=iy%2BroXZT%2BxcVoZKv)

**Listing 5: Twin Sharing Room for Female Students**
- [Listing page](https://www.agoda.com/standard-twin-room-with-shared-bathroom-101-stay/hotel/taipei-tw.html?cid=1844104&ds=H3yW6BwKBkVyJNYT) (Pics 1–4: same source)

**Listing 6: Cozy Private Room with Balcony**
- [Main photo](https://share.google/17fazEdw4Bon2wfzm)
- [Bed](https://www.facebook.com/photo/?fbid=1580134734118296&set=pcb.1580135097451593)
- [Closet](https://www.facebook.com/photo/?fbid=1580134730784963&set=pcb.1580135097451593)
- [Kitchen](https://www.propertyguru.com.sg/listing/for-rent-people-s-park-complex-24396937)
