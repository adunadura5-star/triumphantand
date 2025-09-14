/* ========= Verse of the Day =========
  This uses a simple deterministic "verse-per-day" approach:
  - Choose a verse from the list based on today's date so it changes daily.
  - If the page has an element with id="verse-of-day" the verse will be placed there.
*/
(function(){
  const verses = [
    {text: "I can do all things through Christ who strengthens me.", ref: "Philippians 4:13"},
    {text: "For I know the plans I have for you, declares the Lord.", ref: "Jeremiah 29:11"},
    {text: "For God so loved the world that He gave His only Son.", ref: "John 3:16"},
    {text: "The Lord is my shepherd; I shall not want.", ref: "Psalm 23:1"},
    {text: "Be strong and courageous; do not be frightened.", ref: "Joshua 1:9"},
    {text: "Do not fear, for I am with you; do not be dismayed.", ref: "Isaiah 41:10"},
    {text: "Trust in the Lord with all your heart.", ref: "Proverbs 3:5"},
    {text: "Commit your works to the Lord, and your plans will be established.", ref: "Proverbs 16:3"},
    {text: "But seek first the kingdom of God...", ref: "Matthew 6:33"},
    {text: "Cast all your anxiety on him because he cares for you.", ref: "1 Peter 5:7"}
  ];

  function getVerseOfDay(){
    const start = new Date(2025,0,1); // fixed start reference (Jan 1, 2025)
    const today = new Date();
    const diffDays = Math.floor((today - start) / (1000*60*60*24));
    const index = Math.abs(diffDays) % verses.length;
    return verses[index];
  }

  // place verse into pages that have #verse-of-day and #verse-credit
  const vEl = document.getElementById('verse-of-day');
  const vCreditEl = document.getElementById('verse-credit');
  if(vEl){
    const v = getVerseOfDay();
    vEl.textContent = `"${v.text}"`;
    if(vCreditEl) vCreditEl.textContent = `— ${v.ref}`;
  }

  /* ======= Mobile nav toggle & active link highlighting ======= */
  function makeNavToggle(buttonId, navId){
    const btn = document.getElementById(buttonId);
    const nav = document.getElementById(navId);
    if(!btn || !nav) return;
    btn.addEventListener('click', ()=> {
      nav.classList.toggle('open');
    });
  }

  // attach toggles for possible multiple header instances
  makeNavToggle('nav-toggle', 'main-nav');
  makeNavToggle('nav-toggle-2', 'main-nav-2');
  makeNavToggle('nav-toggle-3', 'main-nav-3');
  makeNavToggle('nav-toggle-4', 'main-nav-4');
  makeNavToggle('nav-toggle-5', 'main-nav-5');
  makeNavToggle('nav-toggle-6', 'main-nav-6');
  makeNavToggle('nav-toggle-7', 'main-nav-7');

  // mark active link by comparing pathname
  const links = document.querySelectorAll('.nav-link');
  links.forEach(a => {
    const href = a.getAttribute('href');
    if (href && location.pathname.endsWith(href)) {
      a.classList.add('active');
    }
  });

})();
