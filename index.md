---
layout: main
title:
permalink: /
---

<section class="section" id="about">
    <h2 class="section-title">About</h2>
    <div class="about-text">
        <p>
            Hi! I am Krisha Mehta, a PhD student in the <a href="https://cs.uchicago.edu/" target="_blank">Department of Computer Science</a> at the <a href="https://www.uchicago.edu/" target="_blank">University of Chicago</a>. I am advised by Prof. <a href="https://people.cs.uchicago.edu/~kalea/" target="_blank">Alex Kale</a> at the <a href="https://data-cognition-lab.org/" target="_blank">Data Cognition Lab</a>.
        </p>
        <p>
            I am interested in information asymmetry in data interaction: situations where the people who create, share, and consume data know different things. Drawing on psychology, behavioral economics, privacy, and HCI, I study how both what information a visualization contains and how that information is presented shape the way people reason, negotiate, and make decisions.
        </p>
        <p>My recent work examines:</p>
        <ul class="about-list">
            <li><a href="#pub-disclosure">How designers show, hide, and distort information</a> under various disclosure constraints</li>
            <li><a href="#pub-purrsuasion">How people with asymmetric access</a> use visualizations for negotiated data sharing</li>
            <li><a href="#pub-geospatial">How uncertainty representations</a> with varying informativeness influence decision-making</li>
        </ul>
        <p>
            Apart from research, I love to buy and read books (yes, those are two separate hobbies) and can cook a mean daal makhani.
        </p>
    </div>
</section>

<section class="section" id="news">
    <h2 class="section-title">What's New</h2>
    <ul class="news-list">
        <li class="news-item">
            <span class="news-date">Dec 2026</span>
            <span>Gave a talk and presented a poster at the UChicago DSI Research Day.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Oct 2026</span>
            <span>Presented my research at the People and Technology Seminar at UChicago.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Sep 2026</span>
            <span>Submitted two first-author papers to CHI 2027.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Jul 2026</span>
            <span>Selected to present at the Doctoral Colloquium at IEEE VIS 2026.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Jun 2026</span>
            <span>Attended the PrivaCI Symposium at UIUC.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Winter–<br>Spring 2026</span>
            <span>Organized the People and Technology Seminar at UChicago.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Oct 2025</span>
            <span>TAing DATA 23700: Visualization for Data Science.</span>
        </li>
        <li class="news-item">
            <span class="news-date">Aug 2025</span>
            <span>Our paper <a href="https://arxiv.org/abs/2508.08383" target="_blank">"Designing for Disclosure in Data Visualizations"</a> was accepted at IEEE VIS!</span>
        </li>
        <li class="news-item">
            <span class="news-date">Jul 2025</span>
            <span>Presented a poster at the Gordon Research Conferences.</span>
        </li>
    </ul>
</section>

<section class="section" id="publications">
    <h2 class="section-title">Publications</h2>
    <div class="pub-list">

        <div class="publication" id="pub-purrsuasion">
            <div class="pub-layout">
                <div class="pub-teaser">
                    <img src="/img/purrsuasion/teaser.png" alt="Purrsuasion teaser figure">
                </div>
                <div class="pub-details">
                    <div class="pub-tags"><span class="pub-tag">Disclosure</span><span class="pub-tag">Trust &amp; Negotiation</span></div>
                    <div class="pub-title">Investigating Ethical Data Communication with <em>Purrsuasion</em>: An Educational Game about Negotiated Data Disclosure</div>
                    <div class="pub-authors">
                        <span class="me">Krisha Mehta</span>, Sami Elahi, Alex Kale
                    </div>
                    <div class="pub-venue">Under Submission</div>
                    <div class="pub-links">
                        <a href="/papers/purrsuasion.pdf" target="_blank" class="pub-link">PDF</a>
                    </div>
                    <div class="pub-abstract">
                        Ethical dilemmas in visualization design often arise from situational constraints that limit disclosure of source data, yet these conditions remain hard to simulate in teaching and research settings. To address this, we contribute <em>Purrsuasion</em>, an open-source data communication game where participants play the roles of data providers designing visualizations subject to disclosure constraints and data seekers requesting information and awarding a contract. We deploy <em>Purrsuasion</em> in an undergraduate data science class (N = 27), gathering gameplay data to support a mixed-methods analysis of students' communication dynamics, problem solving, and trust formation.
                    </div>
                </div>
            </div>
        </div>

        <div class="publication" id="pub-geospatial">
            <div class="pub-layout">
                <div class="pub-teaser">
                    <img src="/img/geospatial/teaser.png" alt="Geospatial uncertainty teaser figure">
                </div>
                <div class="pub-details">
                    <div class="pub-tags"><span class="pub-tag">Uncertainty</span><span class="pub-tag">Decision-Making</span></div>
                    <div class="pub-title">Evaluating Uncertainty Visualizations for Geospatial Decision-Making</div>
                    <div class="pub-authors">
                        <span class="me">Krisha Mehta</span>, Julia Koschinsky, Alex Kale
                    </div>
                    <div class="pub-venue">Under Submission</div>
                    <div class="pub-links">
                        <a href="/papers/geospatial.pdf" target="_blank" class="pub-link">PDF</a>
                    </div>
                    <div class="pub-abstract">
                        Choropleth maps are widely used for decision-making in research and policy. Although the data they represent often contain uncertainty, it is rarely visualized because it is difficult to encode alongside estimates and may be hard for viewers to interpret. We contribute a pre-registered, crowdsourced experiment examining how people make resource-allocation decisions across eight uncertainty visualizations, chosen to represent important design dimensions for uncertainty representation. We find a tradeoff between sensitivity to evidence and bias relative to the normative decision criterion, and show how this tradeoff interacts with geospatial factors such as the relative size and number of areal units.
                    </div>
                </div>
            </div>
        </div>

        <div class="publication" id="pub-disclosure">
            <div class="pub-layout">
                <div class="pub-teaser">
                    <img src="/img/disclosure/Comic.png" alt="Designing for Disclosure teaser figure">
                </div>
                <div class="pub-details">
                    <div class="pub-tags"><span class="pub-tag">Disclosure</span><span class="pub-tag">Privacy</span></div>
                    <div class="pub-title">Designing for Disclosure in Data Visualizations</div>
                    <div class="pub-authors">
                        <span class="me">Krisha Mehta</span>, Gordon Kindlmann, Alex Kale
                    </div>
                    <div class="pub-venue">IEEE Transactions on Visualization and Computer Graphics, 2025</div>
                    <div class="pub-links">
                        <a href="https://arxiv.org/abs/2508.08383" target="_blank" class="pub-link">PDF</a>
                        <a href="https://arxiv.org/abs/2508.08383" target="_blank" class="pub-link">arXiv</a>
                    </div>
                    <div class="pub-abstract">
                        <!-- Add your abstract here -->
                        Data visualizations often communicate more than their designers intend—revealing sensitive information about individuals or groups in ways that may undermine privacy. This paper examines how visualization designers can intentionally reason about what information is disclosed, to whom, and under what conditions. We present a framework for designing for disclosure, drawing on concepts from privacy theory and data ethics, and illustrate its application through a set of annotated design examples.
                    </div>
                </div>
            </div>
        </div>

    </div>
</section>
