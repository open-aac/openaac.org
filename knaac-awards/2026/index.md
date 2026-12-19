---
layout: post
title: The 2026 knAAC Awards
page_title: The 2026 knAAC Awards
description: Keepers and Noteworthies in AAC
display_image: /images/2026/knaac/knaac-banner.png
image: /images/2026/knaac/knaac-link.png
bg: 4
---
<style>
  h3 {
    cursor: pointer;
  }
  h3.expanded {
    text-decoration: underline;
    font-size: 22px;
  }
  .nominee {
    display: inline-block;
    vertical-align: top;
    padding: 5px 10px;
    border: 1px solid #aaa;
    border-radius: 10px;
    margin-bottom: 10px;
    text-align: center;
    max-width: 50%;
    margin-right: 15px;
    overflow: hidden;
  }
  .nominee h4 {
    overflow-wrap: break-word;
    word-break: keep-all;
  }
  .nominees:not(.expanded) .nominee:not(.winner) {
    height: 210px;
    box-sizing: border-box;
  }
  .nominees:not(.expanded) .nominee:not(.winner) h4 {
    max-width: 190px;
    margin: 0 auto;
    max-height: 66px;
    line-height: 22px;
    overflow: hidden;
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
  }
  .nominees.expanded .nominee h4:hover {
    text-decoration: underline;
  }
  .nominees .nominee.winner h4:hover {
    text-decoration: underline;
  }
  .nominee .img {
    height: auto;
    max-height: 70px;
    width: auto;
    max-width: 100%;
    object-fit: contain;
    object-position: center;
    display: block;
    margin: 0 auto;
  }
  .nominees:not(.expanded) .nominee:not(.winner) .img {
    max-width: 190px;
    height: 70px;
  }
  .nominee .photo {
    height: 120px;
    max-width: 150px;
    object-fit: contain;
    object-position: center;
    display: block;
    margin: 0 auto;
    max-width: 200px;
    border-radius: 10px;
  }
  .nominee .sub {
    display: block;
    color: #888;
    overflow: hidden;
    font-weight: normal;
    max-width: 200px;
    font-size: 13px;
    line-height: 14px;
    margin: 0 auto;
  }
  .nominees:not(.expanded) .nominee:not(.winner) .sub {
    width: 100%;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .nominee .sub a {
    color: #0000ee;
    text-decoration: underline;
    border-bottom: none;
  }
  .nominee .sub a:visited {
    color: #551a8b;
  }
  .nominee .sub:after {
    display: block;
    clear: both;
    content: "";
  }
  .nominees {
    margin-left: 30px;
    cursor: pointer;
    margin-bottom: 50px;
  }
  .nominees.expanded, .nominees .nominee.winner{ 
    cursor: inherit;
  }
  .nominees .nominee.winner {
    border-color: #053286;
    border-width: 3px;
    padding: 15px 20px;
    box-shadow: 5px 5px 15px #053286;
    position: relative;
    overflow: hidden;
  }
  .nominees .nominee.winner:before {
    content: "";
    float: left;
    width: 35px;
    height: 50px;
    background-image: url(/images/2024/knaac/knaac-mini.png);
    background-size: contain;
    background-repeat: no-repeat;
    margin-right: 10px;
    margin-top: -5px;
  }
  .nominees .nominee.winner:after {
    content: "SELECTED";
    display: block;
    color: #fff;
    background: #ec0000;
    position: absolute;
    top: 25px;
    right: -35px;
    width: 150px;
    transform: rotate(45deg);
    text-align: center;
  }
  .nominees .nominee.winner.special:after {
    display: none;
  }
  .nominees .nominee.runner-up {
    position: relative;
    overflow: visible;
    border-width: 3px;
    border-color: #014f9b;
    padding-top: 20px;
  }
  .nominees.expanded .nominee.runner-up {
    display: flow-root;
    padding: 40px 20px 15px;
  }
  .nominees .nominee.runner-up:after {
    content: "RUNNER-UP";
    display: block;
    color: #fff;
    background: #014f9b;
    position: absolute;
    top: -10px;
    left: 50%;
    transform: translateX(-50%);
    width: 150px;
    line-height: 20px;
    text-align: center;
  }

  .nominees.expanded .img, .nominees .nominee.winner .img { 
    height: 220px;
    max-height: 220px;
    max-width: 300px;
    float: left;
    margin-right: 10px;
  }
  .nominees.expanded .photo, .nominees .nominee.winner .photo { 
    height: 400px;
    width: 400px;
    float: left;
    margin-right: 10px;
  }
  .nominees.expanded .img, .nominees.expanded .nominee.winner .img {
    float: none;
    margin: 0 auto 15px;
  }
  .nominees.expanded .photo, .nominees.expanded .nominee.winner .photo {
    float: none;
    margin: 0 auto 15px;
  }
  .nominees.expanded h4, .nominees .nominee.winner h4 {
    font-size: 20px;
    font-weight: bold;
  }
  .nominees.expanded .nominee, .nominees .nominee.winner {
    display: block;
    max-width: 100%;
    text-align: left;
    margin-bottom: 20px;
  }
  .nominees.expanded .nominee .sub, .nominees .nominee.winner .sub {
    font-size: 16px;
    line-height: 20px;
    height: auto;
    max-width: none;
    color: #000;
  }
  h3 {
    font-weight: bold;
  }
  h3 img {
    height: 50px;
    vertical-align: middle;
    margin-right: 5px;
  }
  h3:after {
    content: '\25BE';
    display: inline-block;
    margin-left: 8px;
    font-size: 0.7em;
    transition: transform 0.2s ease;
    vertical-align: middle;
  }
  h3.expanded:after {
    transform: rotate(180deg);
  }
  .cta-button {
    white-space: normal;
    overflow: visible;
    text-overflow: clip;
  }
  .cta-button.donate img {
    float: left;
    width: 80px;
  }
	@media (max-width: 800px) {
    .nominees {
      margin-left: 0;
    }
    .nominee {
      max-width: 100%;
      margin-right: 0;
    }
    .nominees .nominee.winner .photo { 
      float: none;
      margin: 0 auto 10px;
    }
    .nominees .nominee.winner .img { 
      float: none;
      margin: 0 auto 10px;
      max-width: 100%;
    }
    .cta-button {
      font-size: 20px !important;
      height: auto !important;
      line-height: 1.4 !important;
      padding: 15px 10px !important;
    }
    .cta-button.donate img {
      width: 50px;
    }
  }
</style>
<p>
  Welcome to the third annual knAAC Awards! Short for
  "Keepers and Noteworthies in AAC", the knAAC Awards
  are all about highlighting the wonderful work happening
  in the world of AAC! We want to help celebrate the 
  unsung heroes of AAC who go above and beyond, not for fame or money, but because they see the impact it can make for underserved populations around the world.
</p>
<p>
  All of these people and products have done impressive
  work, and we are grateful for how their 
  contributions have helped AAC users. Our goal is not
  to run a popularity contest, but instead to try
  to bring attention to all of the nominees, and 
  maybe have a little fun like a chilli cook-off
  or voting for our favorite superheroes.
</p>
<p>
    Special thanks to Brandi Wentland for assistance with descriptions!
</p>

<p>
    We rely on <b>the donations of everyday folks</b>
    in the AAC community
    in order to keep our work effective, strategic and unbiased.
    Please consider making a donation today to help us continue
    our work!
</p>

<div style='width: 400px; max-width: 100%; margin: 0 auto;'>
  <a href="https://www.paypal.com/donate/?hosted_button_id=6V5ENEGE6MG28" class="button fit special cta-button donate" style='font-size: 30px; height: 120px; line-height: 40px; padding: 20px 10px;'>
    <img src="/images/paypal.png"/>
    Donate to<br/>OpenAAC
  </a>
</div>

<h2>2026 knAAC Awards Categories</h2>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4e3.svg'/> AAC Advocate of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <h4>Chris Klein</h4>
      <img src="/images/2026/knaac/chrisklein.jpg" class='img' alt='' />
      <span class='sub'>
        Chris Klein is a lifelong AAC user, disability advocate, author, pastor, and founder of Device Verses. He has spent decades advocating for the inclusion and full participation of people who use AAC. His current work developing free, open-source AAC and light-tech resources for faith-based settings addresses an important area of community access that is often overlooked.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Beth Moulam</h4>
      <img src= "/images/2026/knaac/bethmoulam.webp" class='img' alt='' />
      <span class='sub'>
      Beth Moulam has had a lifelong passion to empower augmentative and alternative communication (AAC) users to fulfil their own communication potential. As an advocate Beth draws on both her own lived experience of using AAC and assistive technology on a daily basis for nearly 30 years, combining this with post-graduate research skills in social policy. She has a Master of Research (Distinction) in social policy from the University of York, this focused on the effectiveness of policy and provision of AAC for children in England. Beth volunteers as a Trustee with Communication Matters; the UK Chapter of ISAAC, and is Patron of 1 Voice; a UK charity for young AAC users and their families. In 2024 Beth was awarded by Manchester Metropolitan University an honorary PhD for her advocacy work and as a Paralympian, having represented Great Britain in the sport of boccia at Tokyo 2020. In 2024 she was also nominated on the Disability Power 100 list (top UK disabled influencers) as the UK’s Number 1 Grassroots and Community advocate.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Randi Brown</h4>
      <img src="/images/2026/knaac/randibrown.avif" class='img' alt='' />
      <span class='sub'>
        Randi Brown is an SLP, AAC specialist, and lead SLP and Product Innovator for VoiceBridge AAC. In her work in Azle ISD, she has helped expand access to AAC for students with complex communication needs while supporting teachers and staff in increasing language exposure and AAC use throughout the school day.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <h4>The endever* corbin<br/>et al polycule</h4>
      <img src= "/images/2025/endever_corbin.jpg" class='img' alt='' />
      <span class='sub'>
        endever* corbin, their partner, and their partner's partner are raising their baby in a trilingual (English, Russian, ASL), AAC-using household. The baby has had access to multimodal AAC since birth and has already communicated their first message using AAC.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f60e.svg'/> AAC Teen Advocate of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='2'>
      <h4>Tristan</h4>
      <span class='sub'>
        Tristan is an AAC user and emerging self-advocate who shares his experiences and perspectives as a nonspeaking autistic teen. Through AAC community groups, publications, and ImpAACt Voices, Tristan has spoken about communication, connection, self-advocacy, and choosing his own goals.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>LJ</h4>
      <span class='sub'>
        LJ is a dedicated teen advocate who uses AAC to promote inclusion, accessibility, and greater understanding of the experiences of students with disabilities. He has presented at national conferences including ATIA and ASHA, and serves as a PRC-Saltillo Ambassador advocating for greater representation of AAC users.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <h4>Sirish Saride</h4>
      <span class='sub'>
        As a high school student, Sirish has taken the initiative to advocate for students with complex communication needs by designing and creating core communication boards for special education classrooms, including placemats that support communication during mealtimes.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4f9.svg'/> AAC Presenter of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <h4>Lance McLemore</h4>
      <img src="/images/2026/knaac/lancemclemore.jpg" class='img' alt='' />
      <span class='sub'>
        Lance McLemore brings the essential perspective of an AAC user to professional education. Through presentations, keynotes, and research collaborations, he challenges assumptions about communication and disability while addressing self-determination, relationships, community participation, and communication access.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Brenda Del Monte</h4>
      <img src="/images/2026/knaac/brendadelmonte.jpg" class='img' alt='' />
      <span class='sub'>
    <p>
        Brenda Robertson Del Monte is a Speech Language Pathologist and an assistive technology evaluator and facilitator, who has worked with people with disabilities for over 20 years.
​    </p>
    <p>
        Her passion has been working with people who are not functionally verbal and use communication devices to help them communicate. She specializes in working with those with complicated bodies who have limited ways to access augmentative and alternative communication (AAC). She currently speaks globally on AI & AAC.
    </p>
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Chris Bugaj</h4>
      <img src= "/images/2026/knaac/chrisbugaj.jpg" class='img' alt='' />
      <span class='sub'>
    <p>
        Christopher R. Bugaj, MA CCC‐SLP is a founding member of the Assistive Technology Team for Loudoun County Public Schools. Chris co-hosts the Talking With Tech podcast featuring interviews and conversations about augmentative and alternative communication and has hosted The A.T.TIPSCAST; a multi‐award winning podcast featuring strategies to design educational experiences. Chris is the author of The New Assistive Tech: Make Learning Awesome For All, published by the International Society for Technology in Education (ISTE). Chris is the co-author of Inclusive Learning 365: EdTech Strategies for Every Day of the Year and The Practical (and Fun) Guide to Assistive Technology in Public Schools both of which are also published by ISTE. Chris co-authored two chapters for a book published by Brookes Publishing titled Technology Tools for Students with Autism. Chris co‐produces and co‐authors the popular Night Light Stories podcast which features original stories for children of all ages. Chris has presented over 550 live or digital sessions at local, regional, state, national and international events, including TEDx.
    </p>
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Rachel Madel</h4>
      <img src= "/images/2026/knaac/rachelmadel.jpg" class='img' alt='' />
      <span class='sub'>
      Rachel Madel is a Los Angeles-based speech-language pathologist dedicated to coaching parents and professionals on the use of technology to support communication. Rachel presents both nationally and abroad on using technology and augmentative alternative communication (AAC) to support language development in children with a variety of diagnoses. She owns a private practice in Los Angeles, California where she specializes in the assessment and treatment of children who are using AAC.  Her work has been featured in Autism Parenting Magazine, Speech Science, Praactical AAC, Xceptional Ed, Teachers with Apps and ChildNEXUS. She is the founder of a digital media company that provides educational resources, therapy materials and training videos to help support parents and professionals of children with with complex communication needs. 
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <h4>Rachael Langley</h4>
      <img src= "/images/2026/knaac/rachellangley.jpg" class='img' alt='' />
      <span class='sub'>
      Rachael Langley is a speech-language pathologist working as an Augmentative/Alternative Communication (AAC) Consultant in Michigan. Her 20-year career has focused primarily on supporting students with complex communication needs. Rachael is one of the founders and organizers of #TalkingAAC, a conference focused specifically on AAC learning. Rachael has presented at local, state, and national conferences in the United States. She enjoys creating graphics and other materials related to AAC implementation.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f9ea.svg'/> AAC Researcher of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='3'>
      <h4>Lori Geist</h4>
      <img src="/images/2026/knaac/lori_geist.avif" class='img' alt='' />
      <span class='sub'>
        Lori Geist's research focuses on improving communication, language, literacy, and academic outcomes for individuals with complex communication needs. Her work has examined AAC-mediated classroom participation, receptive vocabulary instruction, and the use of technology to support effective AAC intervention, including federally funded projects such as Project Converse, Building Bridges, and Project Open.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Sofia Benson-Goldberg,<br/>PhD</h4>
      <img src="/images/2026/knaac/sofia.webp" class='img' alt='' />
      <span class='sub'>
        Dr. Benson-Goldberg's research advances important areas of AAC, including literacy, multimodal communication, access, and inclusive technology design. Her innovative work has used eye-tracking to explore literacy abilities and incorporated AAC users into technology design and evaluation.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <h4>Janice Light</h4>
      <img src="/images/2026/knaac/janice_light.webp" class='img' alt='' />
      <span class='sub'>
      Janice is an American academic who held the Hintz Family Endowed Chair in Children's Communicative Competence in the Department of Communication Sciences and Disorders at Pennsylvania State University. As a Distinguished Professor, she taught graduate courses and seminars in augmentative and alternative communication (AAC) and developed an internationally recognized research program in AAC.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <h4>Alyssa Hillary Zisk</h4>
      <img src="/images/2026/knaac/AlyssaZisk.png" class='img' alt='' />
      <span class='sub'>
      Alyssa's work continuously expands and breathes new life into the field of AAC. As a researcher, their work has pushed the field to reexamine its held assumptions. Their recent work includes <a href ="https://doi.org/10.1080/07434618.2025.2588563"> a research survey on AAC terminology</a>, and as an accomplished and skilled presenter delivered their keynote <a href = "https://www.assistiveware.com/blog/aac-users-deserve-more-than-crumbs">"AAC Users Deserve More Than Crumbs" </a> at ISAAC's Virtual Conference. A theme of Alyssa's work is connecting resources, highlighted by their involvement in the <a href = "https://autihub.org/en/aasp/">Autistic Autism Scholarship Project. </a>
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f5e8.svg'/> AAC Community Leader of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <h4>Chris Klein</h4>
      <img src="/images/2026/knaac/chrisklein.jpg" class='img' alt='' />
      <span class='sub'>
        Chris Klein has spent years building spaces where AAC users can connect, develop relationships, and become leaders within their community. Through ImpAACt Voices, AAC Hangouts, in-person events, and Device Verses, he has created opportunities for AAC users to meet peers, share experiences, and develop meaningful connections.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Amanda Hartmann</h4>
      <img src= "/images/2026/knaac/amanda_hartmann.webp" class='img' alt='' />
      <span class='sub'>
      Amanda Hartmann has been a Speech-Language Pathologist and an AAC enthusiast for over 25 years. She has helped many children who use AAC and the people that support them. She is passionate about connecting with and advocating for people who use AAC.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <h4>Caroline Gaddy</h4>
      <img src= "/images/2026/knaac/caroline_gaddy.png" class='img' alt='' />
    <span class='sub'>
      Caroline Gaddy, MFA, MA, CCC-SLP (they/she) is a speech-language pathologist, AAC specialist, disability advocate, and neurodiversity educator. They are a Learning Consultant for Tobii Dynavox and also provide education and consultation on neurodiversity-affirming practices through their business, Vibrant Minds, LLC. Caroline worked for many years in school settings as a teacher and an SLP, and also worked in medical settings with adult and pediatric populations, often specializing in supporting communication access for people with multiple disabilities. They have presented at both state and national conferences and coauthored articles on neuro-affirming practices, AAC, and Autistic communication styles. 
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f5bc.svg'/> Symbol-Centric AAC App of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='3'>
    <a href ="https://globalsymbols.com/" target = "_blank">
      <h4>Global Symbols</h4>
      <img src="/images/2026/knaac/globalsymbols-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Global Symbols is expanding access to culturally and linguistically responsive AAC symbols. Its work recognizes that symbols are not culturally neutral and supports resources that better represent users' languages, cultures, communities, and everyday experiences, including exploration of AI-supported symbol generation.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://avazapp.com/products/avaz-aac-app/" target= "_blank">
      <h4>Avaz</h4>
      <img src="/images/2026/knaac/avaz-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Avaz continues to grow its symbol-based vocabulary and features based on ongoing feedback from AAC users and professionals.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://smartboxaac.com/ukie/grid-software/" target='_blank'>
      <h4>Grid 3</h4>
      <img src="/images/2026/knaac/grid3-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        SmartBox's Grid 3 remains a widely used, feature-rich AAC and computer access software package from Smartbox, supporting symbol- and text-based communication alike.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
    <a href = "https://lampwflapp.com/" target=  "_blank">
      <h4>LAMP 3</h4>
      <img src="/images/2026/knaac/lamp-wfl-logo.svg" class='img' alt='' />
      </a>
      <span class='sub'>
        LAMP Words for Life 3 builds on the established LAMP motor-planning approach to vocabulary organization, helping AAC users build consistent, automatic access to language.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href ="https://www.assistiveware.com/products/proloquo" target= "_blank">
      <h4>Proloquo</h4>
      <img src="/images/2026/knaac/proloquo-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Proloquo is AssistiveWare's comprehensive AAC app for iPad and iPhone, designed to grow with users from their first words through adulthood. It pairs an extensive, research-based vocabulary with features like Thinking Space for visualizing and organizing thoughts and Focus Mode for guiding attention without limiting access to vocabulary.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
    <a href= "https://touchchatapp.com/apps/touchchat-hd-aac" target= "_blank">
      <h4>TouchChat HD</h4>
      <img src= "/images/2026/knaac/touchchat.svg" class='img' alt='' />
      </a>
      <span class='sub'>
        TouchChat HD is a symbol-based AAC app from PRC-Saltillo offering customizable vocabulary and robust language development features for a wide range of AAC users.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4ac.svg'/> Text-Centric AAC App of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='2'>
    <a href ="https://www.speechassistant.io/" target= "_blank">
      <h4>Speech Assistant AAC</h4>
      </a>
      <span class='sub'>
        Speech Assistant AAC is one of the most robustly featured text-based AAC apps for the cost, rivaling major TTS apps in communication efficiency features. It includes an ElevenLabs personal voice clone integration for phone calls, and its developer is extremely responsive to feedback and bug fixes.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href = "https://www.therapybox.co.uk/predictable-english" target= "_blank">
      <h4>Predictable</h4>
      <img src="/images/2026/knaac/predictable.avif" class='img' alt='' />
      </a>
      <span class='sub'>
        Predictable provides a robust communication system for AAC users who generate their own messages through text. Features such as word and phrase prediction, personalized vocabulary, saved phrases, and text-to-speech preserve the user's ability to determine exactly what they want to say.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href = "https://dialogueaacapp.com/" target= "_blank">
      <h4>Dialogue AAC</h4>
      <img src="/images/2026/knaac/dialogue-logo.svg" class='img' alt='' />
      </a>
      <span class='sub'>
        Dialogue AAC is a text-based communication app designed to support efficient, personalized messaging for AAC users who communicate through text.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
    <a href = "https://www.assistiveware.com/products/proloquo4text" target= "_blank">
      <h4>Proloquo4Text</h4>
      <img src = "/images/2026/knaac/proloquotext.webp" class='img' alt='' />
      </a>
      <span class='sub'>
        Proloquo4Text is AssistiveWare's text-based AAC app, offering word prediction and efficient message composition for AAC users who communicate through text.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f331.svg'/> Up-And-Coming AAC App of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='2'>
    <a href ="https://avazapp.com/products/avaz-aac-app/" target= "_blank">
      <h4>Avaz</h4>
      <img src="/images/2026/knaac/avaz-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Avaz is an established AAC app that continues to evolve and deserves greater recognition. Its newer Step Up vocabulary and the team's responsiveness to feedback from AAC users and professionals stand out, continuing to listen, collaborate, and make meaningful improvements.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://www.voicebridgeaac.com/" target='_blank'>
      <h4>VoiceBridge AAC</h4>
      <img src="/images/2026/knaac/voicebridge-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        VoiceBridge is an exciting new AAC app created with language development and real-world AAC use in mind. It offers robust vocabulary and includes features that help support language development and track how AAC users communicate across different modalities.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <a href="https://www.talkwithbravo.com/#open-source" target='_blank'>
      <h4>Bravo</h4>
      <img src="/images/2026/knaac/bravo-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Bravo is an open source, cross-platform, free AI powered communication application that can be used with direct selection and with auditory scanning.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://fastaac.com/" target='_blank'>
      <h4>Fast AAC</h4>
      <img src="/images/2026/knaac/fastaac-logo.png" class='img' style='background: #0b1f3a; padding: 8px; border-radius: 6px;' alt='' />
      </a>
      <span class='sub'>
        Fast AAC does a lot of heavy lifting for the community, utilizing AI not to replace clinical and community knowledge but to create a cheaper product that is worthwhile.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://flexspeakaac.com/" target='_blank'>
      <h4>Flexspeak AAC</h4>
      <img src="/images/2026/knaac/flexspeak-logo.svg" class='img' alt='' />
      </a>
      <span class='sub'>
        FlexSpeak supports bilingual communication, letting AAC users switch languages within a single message.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://miyanour.com/" target='_blank'>
      <h4>TypingTalk AAC</h4>
      <img src="/images/2026/knaac/typingtalk-icon.jpg" class='img' alt='' />
      </a>
      <span class='sub'>
        TypingTalk AAC is developed by Samiya, an AAC user. TypingTalk AAC is a free assistive communication app for both Android and iOS
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://www.abilitymic.com/" target= "_blank">
      <h4>AbilityMic</h4>
      <img src= "/images/2026/knaac/abilitymic.jpg" class='img' alt= '' />
      </a>
      <span class='sub'>
        AbilityMic is a new symbol- and text-based AAC app from Poland, developed with AAC specialist and speech therapist Elżbieta Dawidek, that keeps the AAC user in control. It runs fully offline across Apple devices, Windows, Linux, and the browser (with Android in testing), and includes accessibility options like switch scanning, dwell activation, and VoiceOver support built to WCAG 2.2 AA. Optional on-device AI can turn a few tiles into a natural sentence, but only ever as a suggestion the user can accept, edit, or ignore, and a web panel lets SLPs and families build and sync boards remotely by invite.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f31f.svg'/> Best New AAC Feature</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
    <a href = "https://bridgingvoice.org/ios-mirroring/" target= "_blank">
      <h4>Bridging Voice's iOS<br/>Mirroring & Control</h4>
      <img src="/images/2025/knaac/bridging-voice.png" class='img' alt='' />
      </a>
      <span class='sub'>
        The Bridging Voice tech team has developed technology for individuals who use Windows-based Speech Generating Devices to mirror their iPhone or iPad screens onto their SGD and control it using their access method, giving back full function and control of their iOS-based devices.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href ="https://www.voicebridgeaac.com/app" target= "_blank">
      <h4>VoiceBridge's language<br/>sampling feature</h4>
      <img src="/images/2026/knaac/voicebridge-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        VoiceBridge includes built-in language sampling that documents multimodal communication and generates useful language measures, along with interactive picture scenes that give AAC users engaging opportunities to explore vocabulary and build language.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>AI Translation</h4>
      <span class='sub'>
        Recognizing the innovative ways developers are supporting multilingual communication: PRC-Saltillo offers message translation, CoughDrop supports page-level translation, Cboard incorporates translation across menus, and FlexSpeak supports bilingual communication and language switching within a message.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://smartboxaac.com/ukie/news/create-ai-powered-tools-with-smart-prompt/" target= "_blank">
      <h4>Smartbox's Smart Prompt</h4>
      <img src="/images/2026/knaac/grid3-logo.png" class='img' alt=''/>
      </a>
      <span class='sub'>
        Smart Prompt is one of Smartbox's newer AI-assisted additions to the Grid 3 platform, aimed at helping AAC users generate messages more quickly.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
    <a href="https://smartboxaac.com/ukie/grid-software/" target= "_blank">
      <h4>Smartbox's AI Features</h4>
      <img src="/images/2026/knaac/grid3-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Although AI in AAC remains controversial, our nominators and voters feel Smartbox's AI features have been approached with appropriate nuance and care. 
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f91d.svg'/> AAC User Community of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='2'>
      <h4>Out & About</h4>
      <span class='sub'>
        For more than 25 years, Out & About has created opportunities for AAC users to build friendships, communicate, and participate together in real community settings, welcoming AAC users across ages, abilities, devices, and language systems. Now supported by The Nika Project, it continues to grow while remaining centered on friendship, belonging, and AAC-user leadership.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
       <a href="https://ussaac.org/" target='_blank'>
      <h4>USSAAC's AAC-user<br/>social meetups</h4>
      <img src="/images/2026/knaac/ussaac-logo.svg" class='img' alt='' />
      </a>
      <span class='sub'>
        USSAAC's AAC User Social Meetups create accessible opportunities for AAC users to connect, socialize, and build friendships outside of therapy. Virtual meetups remove geographic barriers, while activities such as AAC Family Game Nights create relaxed spaces for AAC users and families to connect
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <a href="https://www.facebook.com/groups/456220758119314/" target='_blank'>
      <h4>Ask me, I'm an<br/>AAC User</h4>
      </a>
      <span class='sub'>
        Ask me, I'm an AAC User is a facebook group where SLP professionals and others can seek the expertise of actual AAC users.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/2139.svg'/> AAC Supporter Community of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='3'>
      <a href="https://qiat.org/" target='_blank'>
      <h4>QIAT</h4>
      <img src="/images/2026/knaac/qiat-logo.gif" class='img' alt='' />
      </a>
      <span class='sub'>
        The QIAT Community is a nationwide grassroots group that includes hundreds of individuals who provide input into the ongoing process of identifying, disseminating, and implementing a set of widely applicable Quality Indicators for Assistive Technology Services in school settings
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <h4>AAC for the SLP</h4>
      <span class='sub'>
        A supportive facebook group for those who work with and evaluate individuals for AAC. 
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <a href="https://www.facebook.com/groups/676728011274573/" target='_blank'>
      <h4>Weave Chat AAC<br/>Community</h4>
      </a>
      <span class='sub'>
        The Weave Chat AAC community page is a safe and inclusive space to share ideas, ask questions, and make suggestions.
        This group was created for the purpose of uniting users of AAC, especially those who use Weave Chat AAC - whether it be the app version, the lite-tech versions, or any combination there of.
        Users come from all areas of the world. It is imperative that we aall remain respectful of each other’s backgrounds and ideas. This group is intended to be a space where you feel safe enough to share ideas, ask questions, and make suggestions
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>AAC and Literacy</h4>
      <span class='sub'>
        AAC and Literacy is a community resource focused on supporting literacy development for AAC users.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4f7.svg'/> AAC Content Creator of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='3'>
      <a href="https://www.instagram.com/communicationspot/" target='_blank'>
      <h4>@communicationspot</h4>
      </a>
      <span class='sub'>
        Helping SLPs create engaging, sensory-rich therapy that builds communication, connection & confidence. 
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://www.instagram.com/spinsandstomps/" target='_blank'>
      <h4>@spinsandstomps on Instagram</h4>
      </a>
      <span class='sub'>
        @spinsandstomps is ran by Erin, a mother of an AAC user. Erin documents her family's day-to-day AAC and gestalt language processing journey, sharing how her daughter uses an AAC device alongside a total communication approach.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <a href="https://www.instagram.com/limpbroozkit/" target='_blank'>
      <h4>Brooke Eby</h4>
      <img src= "/images/2026/knaac/Brooke-Eby.jpg" class='img' alt='' />
      </a>
      <span class='sub'>
        Brooke Eby unfortunately recently passed away at only 37 years old due to complications with ALS, but she accomplished so much in the short time that she had to do so. Brooke was a social media influencer and ALS advocate for the entire 4 years that she lived with this disease. She created and shared a magnitude of content related to AAC and ALS during this time, building up hundreds of thousands of followers across TikTok, Instagram, Facebook, and LinkedIn. In 2023, Brooke founded ALStogether, an online Slack community connecting people with ALS and caregivers, including a channel dedicated specifically to AAC discussions, connections, and resources. Her blogs, social media posts, and more will continue to help other AAC users and potential users for many years to come.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <a href="https://www.instagram.com/mariadeleonslp/" target='_blank'>
      <h4>Maria De Leon, M.S., CCC-SLP, BCS-AAC</h4>
      <img src= "/images/2026/knaac/maria_de_leon.jpg" class='img' alt='' />
      </a>
      <span class='sub'>
        Maria De Leon creates exceptional content focused on bilingual, multilingual, and culturally responsive AAC practice. Through VocesAAC, BilingüeAAC, @mariadeleonslp, presentations, and trainings, she translates research and complex AAC concepts into practical information clinicians and families can use. Her work encourages professionals to look beyond simply translating vocabulary and consider how language, culture, family perspectives, and lived experiences should shape AAC assessment and intervention.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f3eb.svg'/> AAC Training Resource of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <a href="https://www.angelman.org/stepping-into-aac/" target='_blank'>
      <h4>Stepping Into AAC</h4>
      <img src="/images/2024/stepping.jpeg" class='img' alt='' />
      </a>
      <span class='sub'>
        Stepping into AAC provides families and communication partners with a practical, approachable way to learn how to support AAC. Rather than overwhelming families with terminology, it breaks AAC implementation into manageable steps and everyday activities. The freely available materials address modeling, communication opportunities, responding to different forms of communication, and supporting participation. It bridges the gap between receiving an AAC system and knowing how to support meaningful communication and language development in daily life.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://bridgingvoice.org/trainings-and-education/" target='_blank'>
      <h4>Bridging Voice<br/>Trainings</h4>
      <img src="/images/2025/knaac/bridging-voice.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Bridging Voice hosts free, monthly live trainings on AAC that are open to anyone, including clients, families, caregivers, and professionals. Professionals can earn a Professional Development Certificate for attending live, and every session is recorded and posted to the Bridging Voice website and YouTube channel for free, on-demand access.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <a href="https://aaclearningjourney.com" target='_blank'>
      <h4>AAC Learning Journey</h4>
      <img src="/images/2026/knaac/AACLearn.png" class='img' alt='' />
      </a>
      <span class='sub'>
        AAC Learning Journey offers comprehensive, practical training for professionals supporting individuals who use AAC, including self-paced e-learning and instructor-led courses on AAC implementation, device and app programming, access methods, literacy, and communication partner support. Many courses are free, and several offer ASHA CEUs or certificates of attendance.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://ableu.ablenetinc.com/" target='_blank'>
      <h4>AbleU</h4>
      <img src="/images/2026/knaac/ableu-logo.webp" class='img' alt='' />
      </a>
      <span class='sub'>
        AbleU is AbleNet's platform offering accessible, self-paced training resources for educators and support staff working with AAC and assistive technology.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f310.svg'/> AAC Community Site of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <a href="https://omazingkidsllc.com/omazing-kids-aac-resource-links/" target='_blank'>
      <h4>OMazing Kids<br/>AAC Consulting</h4>
      <img src="/images/2024/knaac/omazing-kids.jpeg" class='img' alt='' />
      </a>
      <span class='sub'>
        OMazing Kids AAC Consulting has become an invaluable reference hub for the AAC community. Angela Moorad consistently researches, tests, compares, and documents AAC apps, vocabulary systems, features, access options, and updates. She identifies meaningful differences and limitations rather than simply recommending favorite systems, helping clinicians, families, and supporters navigate an increasingly complex AAC landscape.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href = "https://www.aaccessible.org/" target= "_blank">
      <h4>AACcessible</h4>
      <img src= "/images/2026/knaac/new%20AACcessible%20logo%20black.avif" class='img' alt='' />
      </a>
      <span class='sub'>
        AACcessible is a community resource nominated this year for supporting accessible AAC information and education.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
    <a href ="https://communicationfirst.org/mission/" target= "_blank">
      <h4>Communication First</h4>
      <img src= "/images/2026/knaac/communicationfirst.png" class='img' alt='' />
      </a>
      <span class='sub'>
        CommunicationFIRST is a nonprofit organization led by people with speech-related disabilities, dedicated to protecting and advancing the communication rights of people with speech-related disabilities.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f5a8.svg'/> Printable AAC Tool of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='2'>
      <a href="https://lessonpix.com/" target='_blank'>
      <h4>LessonPix Grid Books</h4>
      <img src="/images/2024/knaac/lessonpix.png" class='img' alt='' />
      </a>
      <span class='sub'>
        LessonPix Grid Books provide a creative way to combine AAC, language, and literacy while maintaining access to communication vocabulary. They can be customized for individual users, interests, vocabulary, and instructional goals and incorporated into shared reading and interactive learning activities. LessonPix moves printable AAC beyond static communication boards, supporting commenting, answering questions, making choices, retelling, and other meaningful language interactions in an affordable, adaptable format.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
    <a href= "https://www.nerchat.com/" target= "_blank">
      <h4>Glint</h4>
      <img src="/images/2026/knaac/glint_only_logo_wide_v6_white.png" class='img' style='background: #14141e; padding: 8px; border-radius: 6px;' alt='' />
      </a>
      <span class='sub'>
            Glint offers printable templates that can be generated quickly, leveraging generative AI. 
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href="https://www.everway.com/products/symbolstix-prime/" target= "_blank">
      <h4>SymbolStix Prime</h4>
      <img src= "/images/2026/knaac/symbolstix.avif" class='img' alt='' />
      </a>
      <span class='sub'>
        SymbolStix Prime is an AAC communication and authoring tool designed for students with disabilities or special educational needs.<br>With over 100,000 symbols, it gives students meaningful ways to understand, express themselves and take part in learning, building the foundations for a more neuroinclusive classroom.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href ="https://globalsymbols.com/" target = "_blank">
      <h4>Global Symbols</h4>
      <img src="/images/2026/knaac/globalsymbols-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Global Symbols offers printable, culturally and linguistically responsive AAC symbols and resources for communities around the world.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://www.myboardmaker.com/Subscription/PersonalEditionLearnMore" target= "_blank">
      <h4>Boardmaker</h4>
      <img src= "/images/2026/knaac/boardmaker.png" class='img' alt=''>
      </a>
      <span class='sub'>
        Boardmaker is a longstanding symbol-based software platform used to create customized, printable AAC materials and communication boards.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4cb.svg'/> AAC Assessment Tool of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <a href="https://www.tobiidynavox.com/products/dagg-3" target='_blank'>
      <h4>DAGG-3</h4>
      <img src="/images/2025/dagg3.png" class='img' alt='' />
      </a>
      <span class='sub'>
        DAGG-3 provides a structured framework for assessing and supporting an individual’s development as an AAC communicator. DAGG-3 looks beyond device operation to consider broader areas of communicative competence and can help identify strengths, areas for growth, and meaningful intervention priorities. It is useful not only for assessment, but also for goal development and tracking progress over time, making it a practical tool for clinicians supporting AAC users.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <a href="https://www.communicationmatrix.org/" target='_blank'>
      <h4>Communication Matrix</h4>
      <img src="/images/2025/knaac/commmatrix.png" class='img' alt='' />
      </a>
      <span class='sub'>
        The Communication Matrix is an online assessment tool created to help professionals and family members support people with severe communication disorders in their journey toward greater self-expression. The Matrix guides you through a series of questions to answer based on your observations and experiences with the individual, and lets you track and understand progress at a glance.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href = "https://acecentre.org.uk/resources/pragmatics-profile-people-use-aac" target= "_blank">
      <h4>Pragmatic Profile<br/>for AAC Users</h4>
      <img src="/images/2026/knaac/pragmaticprofile.webp" class='img' alt=''>
      </a>
      <span class='sub'>
        The Pragmatic Profile for AAC Users is an assessment tool designed to evaluate the pragmatic and social communication skills of individuals who use AAC.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://humpsoftware.com/index.html" target= "_blank">
      <h4>AAC Genie</h4>
      <img src="/images/2026/knaac/aac_genie.png" class='img' alt=''>
      </a>
      <span class='sub'>
         An informal augmentative and alternative communication (AAC) assessment app for speech-language pathologists, educators, and assistive technology teams planning further evaluation and device trials.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://www.joyzabala.com/links-resources" target= "_blank">
      <h4>SETT</h4>
      <img src="/images/2025/knaac/sett.png" class='img' alt='' />
      </a>
      <span class='sub'>
        The SETT Framework, developed by Joy Zabala, is a widely used framework for guiding AAC and assistive technology assessment by considering the Student, Environment, Tasks, and Tools.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/261d-varxxxUNI.svg'/> Lite-Tech AAC Product of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='3'>
    <a href ="https://aaclanguagelab.com/resources/aac-adventures" target= "_blank">
      <h4>AAC Adventures<br/>by PRC-Saltillo</h4>
      <img src="/images/2026/knaac/aacadventure.png" class='img' alt='' />
      </a>
      <span class='sub'>
        AAC Adventures provides practical, engaging ways to bring AAC into everyday activities and experiences. Through themed adventures such as a day at the lake or a scavenger hunt, it encourages communication partners to model language and creates natural opportunities for AAC users to request, comment, and connect with others.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://www.huntersvoice.net/" target='_blank'>
      <h4>Hunter's Voice</h4>
      <img src="/images/2026/knaac/huntersvoice-logo.avif" class='img' alt=''/>
      </a>
      <span class='sub'>
        Hunter's Voice is a creative example of AAC innovation originating directly from an AAC user. When Hunter's device stopped working, he drew a QWERTY keyboard on paper and communicated by pointing to letters, eventually inspiring wearable keyboard options. This solution reinforces the importance of having multiple ways to communicate. It is simple, portable, and provides an alternative when electronics are unavailable or impractical—most importantly, it grew directly from an AAC user identifying what worked for him.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
    <a href = "https://aaclanguagelab.com/resources/wordpower-manual-communication-boards-prc-saltillo" target= "_blank">
      <h4>PRC-Saltillo's<br/>Poster-size boards</h4>
      <img src="/images/2026/knaac/prcboard.png" class='img' alt='' />
      </a>
      <span class='sub'>
        PRC-Saltillo's poster-size boards offer large-format, low-tech core vocabulary displays for classrooms and community spaces.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <h4>Flip Books by<br/>PRC-Saltillo</h4>
      <img src="/images/2025/knaac/saltillo-flip.jpg" class='img' alt='' />
      <span class='sub'>
        PRC-Saltillo's Flip Books offer a portable, low-tech way to access core and fringe vocabulary across different settings.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f50a.svg'/> Mid-Tech AAC Product of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <a href="https://www.attainmentcompany.com/gotalk-20-lite-touch" target='_blank'>
      <h4>GoTalk Lite<br/>Touch devices</h4>
      <img src="/images/2026/knaac/gotalk_20_lite_touch.jpg" class='img' alt='' />
      </a>
      <span class='sub'>
        GoTalk Lite Touch devices offer simple, durable, light-tech voice output for direct, low-barrier communication.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://www.ablenetinc.com/talkingbrix-2/" target= "_blank">
      <h4>TalkingBrix</h4>
      <img src="/images/2026/knaac/talkingbrix.jpg" class='img' alt=''>
      </a>
      <span class='sub'>
        TalkingBrix is a modular, light-tech AAC product nominated by the community this year.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
    <a href= "https://quicktalkerfreestyle.com/" target= "_blank" alt=''>
      <h4>QuickTalker</h4>
      <img src= "/images/2026/knaac/quicktalker.png" class='img' alt='' />
      </a>
      <span class='sub'>
        QuickTalker is a simple, durable voice-output communication device from Attainment Company, offering an accessible entry point into AAC.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://logantech.com/products/proxtalker" target= "_blank">
      <h4>ProxTalker</h4>
      <img src="/images/2026/knaac/logan_proxtalker.webp" class='img' alt='' />
      </a>
      <span class='sub'>
        ProxTalker is a tactile AAC system that uses physical RFID symbol tokens to trigger spoken output when placed on the device.
    </a>
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f6a8.svg'/> Alternative Access Product of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
      <a href="https://www.controlbionics.com/neuronode" target='_blank'>
      <h4>Control Bionics Trilogy</h4>
      <img src="/images/2026/knaac/controlbionics-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        The NeuroNode Trilogy provides exceptional flexibility for AAC users with complex physical access needs by combining touch, eye gaze, and NeuroNode EMG/spatial control, reflecting the principle that technology should adapt to the individual rather than requiring a single access method.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Communication/Gesture<br/>Dictionary</h4>
      <span class='sub'>
        Honoring all communication is easier for communication partners if idiosyncratic gestures, body movements, and facial expressions are being ascribed meaning in the same manner across partners.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>Kinderboard Keyboard</h4>
      <img src= "/images/2026/knaac/kinderboard.jpg" class='img' alt='' />
      <span class='sub'>
        BigBlu KinderBoard is a large-key computer keyboard that can assist children with vision or motor-skill impairment, and is an excellent first keyboard for any child. Big Blu KinderBoard has big 1-in/2.5-cm oversized keys and large, bold, easy-to-read numbers and letters. The BigBlu KinderBoard features color-coded consonants, vowels, numbers and punctuation marks to help pre-school children learn their character sets
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <h4>PODD auditory<br/>only template</h4>
      <span class='sub'>
        This template adapts the PODD communication system for AAC users who rely on auditory scanning rather than visual access.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4c2.svg'/> Symbol Library of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='3'>
      <h4>Global Symbols</h4>
      <img src="/images/2026/knaac/globalsymbols-logo.png" class='img' alt='' />
      <span class='sub'>
        Global Symbols is expanding what symbol-based AAC can look like across languages, cultures, and communities, with a collaborative, open-access approach and exploration of AI-supported symbol generation offering exciting possibilities for greater personalization and representation.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <a href="https://www.tobiidynavox.com/" target='_blank'>
      <h4>PCS</h4>
      <img src="/images/2026/knaac/tobiidynavox-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        PCS (Picture Communication Symbols) is one of the most widely used AAC symbol sets, developed and maintained by Tobii Dynavox.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
    <a href= "https://aacil.neocities.org/" target= "_blank">
      <h4>AACIL (AAC Image<br/>Library)</h4>
      </a>
      <img src="/images/2026/knaac/aacil.png" class='img' alt='' />
      <span class='sub'>
        An AAC image library made by AAC users for AAC users.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://opensymbols.org" target= "_blank">
      <h4>Open Symbols</h4>
      <img src= "/images/logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        OpenSymbols is an open-access symbol library that aggregates multiple free and open symbol sets for use in AAC systems.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
    <a href= "https://lessonpix.com" target= "_blank">
      <h4>LessonPix</h4>
      <img src= "/images/2024/knaac/lessonpix.png" class='img' alt='' />
      </a>
      <span class='sub'>
        LessonPix is a customizable image library widely used to create personalized AAC materials, worksheets, and visual supports.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f4c4.svg'/> AAC Vocabulary of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1'>
    <a href = "https://www.prc-saltillo.com/wordpower" target= "_blank">
      <h4>WordPower</h4>
      <img src="/images/2026/knaac/prc-saltillo-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        WordPower continues to stand out because it is regularly updated to reflect the language and communication needs of AAC users. Recent updates have introduced features such as Next Logical Word, and it offers multiple vocabulary sizes and layouts combining high-frequency core vocabulary with fringe words and grammatical supports.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://avazapp.com/products/avaz-aac-app/" target = "_blank">
      <h4>Avaz</h4>
      <img src="/images/2026/knaac/avaz-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        Avaz's Step Up vocabulary has been nominated on account of both the strength of the vocabulary and the team's commitment to continued improvement, providing robust core and fringe vocabulary designed to support increasingly flexible, generative communication.
      </span>
    </div>
    <div class='nominee' data-rank='2'>
      <h4>Proloquo Crescendo</h4>
      <img src="/images/2026/knaac/proloquo-logo.png" class='img' alt='' />
      <span class='sub'>
        Proloquo's Crescendo vocabulary is built on years of research and data from over 10,000 AAC users, supporting language growth from first words through adulthood while remaining easy to pick up and use right away.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <a href="https://smartboxaac.com/ukie/grid-software/" target='_blank'>
      <h4>GRID 3</h4>
      <img src="/images/2026/knaac/grid3-logo.png" class='img' alt='' />
      </a>
      <span class='sub'>
        GRID 3's vocabulary resources combine flexible grid-based page sets with built-in supports for literacy and language growth.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
      <h4>PODD</h4>
      <img src="/images/2025/knaac/podd-book.jpeg" class='img' alt='' />
      <span class='sub'>
        PODD (Pragmatic Organisation Dynamic Display) is a well-established communication book and page-set system designed to support robust, flexible language use.
      </span>
    </div>
    <div class='nominee' data-rank='3'>
    <a href= "https://legacy.thinksmartbox.com/voco-chat/" target= "_blank">
      <h4>Voco Chat</h4>
      <img src= "/images/2026/knaac/vocochat.png" class='img' alt='' />
      </a>
      <span class='sub'>
      SmartBox's Voco Chat is a symbol vocabulary with a low-cell count, which enables users to communicate for a wide range of reasons. From saying what you want or asking a question, to telling someone about yourself or having a conversation.<br>Designed to make it easier to create messages, Voco Chat is built on a foundation of six message pathways. It also includes vocabulary to support individuals to participate more, engage in conversations, and be more independent, as well as talk about important topics such as mental health and wellbeing.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f6a9.svg'/> Vendor AAC Blog of the Year</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='2'>
    <a href ="https://www.assistiveware.com/blog" target= "_blank">
      <h4>AssistiveWare</h4>
      <img src="/images/2024/assistiveware.svg" class='img' alt='' />
      </a>
      <span class='sub'>
        The AssistiveWare Blog sets the standard for vendor AAC content. It goes well beyond product information, addressing communication autonomy, language development, AAC implementation, partner strategies, and common misconceptions. We value its commitment to centering AAC-user perspectives and making complex concepts accessible without oversimplifying them.
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <a href="https://www.project-core.com/professional-development-modules/" target='_blank'>
      <h4>PrAACtical AAC</h4>
      <img src="/images/2024/praactical.webp" class='img' alt='' />
      </a>
      <span class='sub'>
        PrAACtical AAC supports a community of professionals and families who are determined to improve the communication and literacy abilities of people with significant communication difficulties. It was founded in 2011 by two SLP professors, Carole Zangari and the late Robin Parker, around a shared passion for AAC.
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/1f3c6.svg'/> Lifetime Achievement (Judges' Selection)</h3>
  <div class='nominees'>
    <div class='nominee' data-rank='1' data-first='true'>
      <h4>Amy Goldman</h4>
      <img src="/images/2026/knaac/amy_goldman.png" class='img' alt='' />
      <span class='sub'>
      <blockquote>
        <p>
        "Amy is a visionary and serves as an invaluable ally and advocate of and with children and adults who rely on AAC to express ourselves and live life to the fullest."- Bob Williams
        </p>
        </blockquote>
        <p>
        Amy is the Past-President of the US Society for Augmentative and Alternative Communication (USSAAC), where she is also active in USSAAC's Disaster Relief Committee. She is the co-coordinator for the AAC strand for the Assistive Technology Industry Association (ATIA) as well as its continuing education content consultant. She is a member of the Board of Directors of the National Council of State Boards in Speech-Language Pathology and Audiology and past chair of the steering committee of the American Speech-Language-Hearing Association's (ASHA) Special Interest Group on AAC.
        </p>
      </span>
    </div>
    <div class='nominee' data-rank='1'>
      <h4>Bob Williams</h4>
      <img src="/images/2026/knaac/Bob_Williams.jpeg" class='img' alt='' />
      <span class='sub'>
      <blockquote>
      <p>
      “I have a vivid memory of the moment I first became aware of Bob Williams and his work. I was in fourth grade, we were tasked to research and do a report on a public figure whose work has had a personal impact on our lives. I was born in 1989, almost exactly a year before the ADA was passed. I grew up in a time of rapid structural change for Disabled students, for Disabled People in general. Although I was a child, it was clearly impressed on me that these were extremely new circumstances - with the ADA, alongside rapid advances in technology, there was a wealth of resources available to me that otherwise wouldn’t have been there a few years earlier.
      </p>
      <p>
      This sudden deluge of resource availability shaped my relationship with technology and electronics. Namely, the early days of AAC tech were very experimental. It was weird, it was wonky - the possibilities were only starting to unravel. The feeling of being in the middle of an unexplored, brand new technological landscape with everyone sharing ideas and resources, trying new things and collaborating with each other, is a feeling I’m continuously chasing. 
      </p>
      <p>
      Of course, Bob wasn’t alone in his work, as he would happily remind you. Like all important work, it came to pass through the coordinated efforts of several people all acting at once towards a common goal. As a fourth grader with cerebral palsy writing a school report, though, it was monumental to see someone who was like me doing that kind of massively influential work for the betterment of social progress. It broadened my perspective of what’s possible, of what I should aim for.“
     </p>
     <p> 
      - Sasha Ell, Director of Operations
    </p>
    </blockquote>
    <blockquote>
    <p>
      “Bob is one of the greatest AAC Communicators in history. He did everything that a person can do. He is my hero.”
    </p>
    <p>
      - Mike Hipple, Project Manager
    </p>
    </blockquote>
    <p>
      It is an absolute honor and privilege for all of us at OpenAAC to express our gratitude and appreciation for Bob Williams, and his work that enabled us to grow up with proper support. 
    </p>
      </span>
    </div>
  </div>
</div>

<div>
  <h3><img src='https://d18vdu4p71yql0.cloudfront.net/libraries/twemoji/2b50.svg'/> Special Mention</h3>
  <div class='nominees'>
    <div class='nominee winner special'>
      <h4>Assistive Technology Team for Loudoun County Public Schools</h4>
      <span class='sub'>
        <p>
          Open AAC would like to celebrate Loudoun County Public Schools' assistive technology team this year. The Loudoun County Public Schools (LCPS) Assistive Technology Team has spent more than two decades empowering educators to design equitable, accessible, and inclusive learning experiences through technology. From its earliest days to the present, the team has been a multidisciplinary group of facilitators bringing diverse expertise from speech-language pathology, special education, occupational therapy, and adapted physical education. Led by Assistive Technology Specialist Christopher Bugaj, the team created the Learning Language With Augmentative/Alternative Communication (LLWAAC) Initiative, which focuses on building a district-wide culture around teaching language using AAC to the masses. This includes equipping staff with modeling devices, facilitating a streamlined, collaborative consideration and selection experience, providing multimodal large-scale professional learning experiences to educators, families, and peers, and coaching communication partners to develop skills necessary to support students who are learning language with AAC.
        </p>
        <p>
          The team includes nine Specialized Instructional Facilitators - Assistive Technology (known as SIF-ATs) who support 100 schools along with all administrative and support staff. Jennifer Dunstan, Jean Garrett, Stacy McBain, Benjamin Mertell, John Millar, Katie Robertson, Jayme Sanchez, Shawnda Saul, and Joyce Sharp work tirelessly to empower educators across the district (and beyond) to design and deliver experiences that help all students learn language with AAC.
        </p>
      </span>
    </div>
  </div>
</div>

<div style='width: 400px; margin: 0 auto; max-width: 100%;'>
  <a href="/donate" class="button fit special" style='font-size: 20px; height: 90px; line-height: 25px; padding: 20px 10px;'>Donate to<br/>OpenAAC</a>
</div>

<p>
  Thank you for supporting the world of AAC! The knAAC
  Awards are one of the important projects we host as
  a non-profit in the AAC community. 
  <a href="/donate">Please consider donating</a> to help
  us continue funding this and other work to help
  lift everyone in the world of AAC!
</p>

<script>
  var toggle = function(list) {
    list.classList.toggle('expanded');
    var h3 = list.parentNode.querySelector('h3');
    if(h3) {
      if(list.classList.contains('expanded')) {
        h3.classList.add('expanded');
      } else {
        h3.classList.remove('expanded');
      }
    }
    sizeNomineeBios();
  };
  document.querySelectorAll('h3').forEach(function(h3) {
    var list = h3.parentNode.querySelector('.nominees');
    if(list) {
      h3.addEventListener('click', function(e) {
        e.preventDefault();
        toggle(list);
      });
    }
  });
  document.querySelectorAll('.nominees').forEach(function(noms) {
    var list = [];
    noms.querySelectorAll('.nominee').forEach(function(nom) {
      nom.final_rank = parseInt(nom.getAttribute('data-rank'), 10) || 10;
      list.push(nom);
      if(nom.getAttribute('data-rank') == '1') {
        nom.classList.add('winner');
      } else if(nom.getAttribute('data-rank') == '2') {
        nom.classList.add('runner-up');
      }
    });
    list = list.sort(function(a, b) {
      if(a.final_rank != b.final_rank) {
        return a.final_rank - b.final_rank;
      }
      var aFirst = a.hasAttribute('data-first'), bFirst = b.hasAttribute('data-first');
      if(aFirst != bFirst) {
        return aFirst ? -1 : 1;
      }
      return Math.random() - 0.5;
    });
    list.forEach(function(nom) {
      noms.appendChild(nom);
    });
    noms.addEventListener('click', function(e) {
      var nom = e.target.closest('.nominee');
      if(!noms.classList.contains('expanded') && (!nom || !nom.classList.contains('winner'))) {
        e.preventDefault();
        toggle(noms);
      }
    });
  })

  var sizeNomineeBios = function() {
    document.querySelectorAll('.nominees.expanded .sub, .nominee.winner .sub').forEach(function(sub) {
      sub.style.maxHeight = '';
      sub.style.webkitLineClamp = '';
    });
    document.querySelectorAll('.nominees:not(.expanded) .nominee:not(.winner)').forEach(function(nom) {
      var sub = nom.querySelector('.sub');
      if(!sub) {
        return;
      }
      var cs = getComputedStyle(nom);
      var contentHeight = nom.clientHeight - parseFloat(cs.paddingTop) - parseFloat(cs.paddingBottom);
      var used = 0;
      nom.querySelectorAll('h4, .img').forEach(function(el) {
        used += el.getBoundingClientRect().height;
      });
      var remaining = Math.max(0, contentHeight - used);
      var lineHeight = parseFloat(getComputedStyle(sub).lineHeight) || 14;
      var lines = Math.max(1, Math.floor(remaining / lineHeight));
      sub.style.maxHeight = remaining + 'px';
      sub.style.webkitLineClamp = lines;
    });
  };
  sizeNomineeBios();
  window.addEventListener('load', sizeNomineeBios);
  var sizeNomineeBiosTimer;
  window.addEventListener('resize', function() {
    clearTimeout(sizeNomineeBiosTimer);
    sizeNomineeBiosTimer = setTimeout(sizeNomineeBios, 150);
  });
</script>
</content>
