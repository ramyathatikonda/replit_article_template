<template>
  <main class="article-container">
    <article class="article">
      <div class="article-header">
        <div class="category">Medbrief</div>
        <h1 class="article-title">{{ article.title }}</h1>
        <div class="article-meta">
          <span class="author">Edited by {{ article.author }}</span>
          <span class="date">{{ article.date }}</span>
        </div>
      </div>

      <div class="article-content">
        <section class="content-section">
          <h2 class="section-title">TOPLINE:</h2>
          <p>{{ article.topline }}</p>
        </section>

        <section class="content-section">
          <h2 class="section-title">METHODOLOGY:</h2>
          <ul class="methodology-list">
            <li v-for="(item, index) in article.methodology" :key="index">{{ item }}</li>
          </ul>
        </section>

        <section class="content-section">
          <h2 class="section-title">TAKEAWAY:</h2>
          <ul class="takeaway-list">
            <li v-for="(item, index) in article.takeaway" :key="index" v-html="item"></li>
          </ul>
        </section>

        <section class="content-section">
          <h2 class="section-title">IN PRACTICE:</h2>
          <p v-html="article.inPractice"></p>
        </section>

        <section class="content-section">
          <h2 class="section-title">SOURCE:</h2>
          <p v-html="article.source"></p>
        </section>

        <section class="content-section">
          <h2 class="section-title">LIMITATIONS:</h2>
          <p>{{ article.limitations }}</p>
        </section>

        <section class="content-section">
          <h2 class="section-title">DISCLOSURES:</h2>
          <p>{{ article.disclosures }}</p>
        </section>
      </div>

      <div class="article-footer-content">
        <p class="ai-notice">This article was created using several editorial tools, including AI, as part of the process. Human editors reviewed this content before publication.</p>
        
        <div class="credits">
          <p><strong>Credits</strong></p>
          <p>Lead image: Mirror Images/Dreamstime</p>
        </div>

        <div class="copyright">
          <p>Medscape Medical News © 2025 WebMD, LLC</p>
          <p>Send comments and news tips to <a href="mailto:news@medscape.net">news@medscape.net</a>.</p>
        </div>

        <div class="citation">
          <p><strong>Cite this:</strong> Edited by {{ article.author }}. {{ article.title }} - Medscape - {{ article.date }}.</p>
        </div>
      </div>
    </article>
  </main>
</template>

<script>
export default {
  name: 'Article',
  data() {
    return {
      article: {
        title: 'Sweeteners Transform Both Weight Loss and Gut Health',
        author: 'Devyani Gholap',
        date: 'November 03, 2025',
        topline: 'Substituting added sugars with sweeteners and sweetness enhancers (S&SEs) as part of a healthy diet for 1 year modestly supports weight loss maintenance and promotes favorable gut microbiota composition changes in adults with overweight or obesity, without adversely affecting cardiometabolic markers.',
        methodology: [
          'Researchers conducted a randomized trial to evaluate the long-term effects of S&SE use on weight-loss maintenance, cardiometabolic risk factors, and gut microbiota composition in 325 adults (median age, 47 years; 71% women) and 36 children (median age, 10 years; 61% girls) with overweight or obesity.',
          'The trial included a 2-month initial phase during which children had to achieve weight stability and adults had to lose ≥ 5% of their initial weight and maintain it, followed by a 10‑month healthy ad libitum intervention for weight loss maintenance.',
          'Participants were randomly assigned to one of two diets providing < 10% of energy from sugars: a diet replacing sugar‑rich products with S&SEs (S&SE group) or the same diet without S&SEs (sugar group).',
          'Gut microbiota composition was analyzed in a subgroup of 137 adults who completed the study.',
          'Primary outcomes were 1‑year changes in body weight and gut microbiota composition in adults. Secondary outcomes included 1-year changes in type 2 diabetes and cardiovascular disease risk factors, BMI‑for‑age z scores in children, and adverse events occurrence.'
        ],
        takeaway: [
          'At 1 year, the S&SE group maintained greater weight loss than the sugar group (mean difference, 1.6 kg; <em>P</em> = .03).',
          'The S&SE group also demonstrated distinct shifts in gut microbiota, with increased abundance of short-chain fatty acid-producing and methane-producing bacteria.',
          'Compared with the sugar group, the S&SE group had greater reductions in BMI and several cholesterol measures at 6 months and in hip circumference at 1 year; in children, BMI-for-age z scores did not significantly differ between groups at 1 year.',
          'The S&SE group reported more adverse events, mainly gastrointestinal symptoms such as abdominal pain, loose stools, and excess intestinal gas.'
        ],
        inPractice: '"S&SEs improve weight control and gut microbiota composition while having neutral effects on metabolic health," the lead author commented in an accompanying <a href="https://www.nature.com/articles/s41574-025-01204-x">research highlight</a>.',
        source: 'The study was led by Michelle D. Pang, BSc, Institute for Nutrition and Translational Research in Metabolism, Maastricht University Medical Centre+, Netherlands. It was <a href="https://www.nature.com/articles/s42255-025-01381-z">published online</a> in <em>Nature Metabolism</em>.',
        limitations: 'The trial had a higher-than-expected dropout rate (40% vs 30%), reducing statistical power. Energy intake may have been underestimated, with baseline consumption about 25% below the estimated energy requirements. Results for children should be interpreted cautiously due to limited sample size and suboptimal compliance. The absence of direct short-chain fatty acid measurements and detailed metagenomic-enabled functional analyses limited interpretation of the metabolic implications of microbiota changes.',
        disclosures: 'The study was funded by the Horizon 2020 programme. One author disclosed receiving honoraria from Nestlé, Unilever, and the International Sweeteners Association, and employment by Novo Nordisk. Other authors disclosed receiving project funding, travel supporting, consultancy fees, and other ties with various organizations.'
      }
    }
  }
}
</script>

<style scoped>
.article-container {
  flex: 1;
  background-color: #fff;
  padding: 40px 20px;
}

.article {
  max-width: 800px;
  margin: 0 auto;
}

.article-header {
  margin-bottom: 30px;
}

.category {
  color: #0066cc;
  font-size: 14px;
  font-weight: 600;
  text-transform: uppercase;
  margin-bottom: 15px;
}

.article-title {
  font-family: 'Merriweather', serif;
  font-size: 36px;
  font-weight: 700;
  line-height: 1.3;
  color: #1a1a1a;
  margin: 0 0 20px 0;
}

.article-meta {
  display: flex;
  gap: 20px;
  color: #666;
  font-size: 14px;
}

.author {
  font-weight: 500;
}

.content-section {
  margin-bottom: 30px;
}

.section-title {
  font-size: 16px;
  font-weight: 700;
  color: #1a1a1a;
  margin: 0 0 15px 0;
  text-transform: uppercase;
}

.article-content p {
  font-size: 16px;
  line-height: 1.7;
  color: #333;
  margin: 0 0 15px 0;
}

.methodology-list,
.takeaway-list {
  margin: 0;
  padding-left: 25px;
}

.methodology-list li,
.takeaway-list li {
  font-size: 16px;
  line-height: 1.7;
  color: #333;
  margin-bottom: 15px;
}

.article-content a {
  color: #0066cc;
  text-decoration: none;
}

.article-content a:hover {
  text-decoration: underline;
}

.article-footer-content {
  border-top: 2px solid #e0e0e0;
  padding-top: 30px;
  margin-top: 40px;
}

.ai-notice {
  font-style: italic;
  font-size: 14px;
  color: #666;
  margin-bottom: 25px;
}

.credits,
.copyright,
.citation {
  margin-bottom: 20px;
}

.credits p,
.copyright p,
.citation p {
  font-size: 14px;
  color: #666;
  margin: 5px 0;
}

.copyright a {
  color: #0066cc;
  text-decoration: none;
}

.copyright a:hover {
  text-decoration: underline;
}
</style>
